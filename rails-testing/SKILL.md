---
name: rails-testing
description: >
  Best-practices guide for writing Rails tests with RSpec, based on BetterSpecs.
  Use this skill whenever the user wants to write, review, or improve tests in Rails,
  RSpec, Capybara, FactoryBot, or asks how to structure specs, contexts, shared
  examples, factories, mocks, or any aspect of testing in Ruby on Rails applications.
  Also trigger this skill when the user asks for help with TDD, test coverage, or
  mentions words like `describe`, `context`, `it`, `let`, `subject`, `expect`.
---

# Rails Testing Best Practices (BetterSpecs)

When helping write or review tests in Rails, follow these guidelines. The goal is for tests to be **clear, fast, maintainable, and reliable**.

---

## 1. Describe your methods clearly

Use the Ruby convention for naming what you're testing:
- `.method` for class methods
- `#method` for instance methods

```ruby
# Bad
describe 'the authenticate method of User' do
describe 'if the user is admin' do

# Good
describe '.authenticate' do
describe '#admin?' do
```

---

## 2. Use contexts (`context`)

Contexts make tests easy to read and organize. Always start the description with **"when"**, **"with"**, or **"without"**.

```ruby
# Bad
it 'has status 200 if logged in' do
it 'has status 401 if not logged in' do

# Good
context 'when logged in' do
  it { is_expected.to respond_with 200 }
end

context 'when not logged in' do
  it { is_expected.to respond_with 401 }
end
```

---

## 3. Keep descriptions short

A spec description shouldn't exceed **40 characters**. If it's longer, split it using a context.

```ruby
# Bad
it 'has status 422 if unexpected params are added' do

# Good
context 'when invalid' do
  it { is_expected.to respond_with 422 }
end
```

---

## 4. A single expectation per test

Each test should verify **a single thing**. This makes it easy to find what failed.

**Isolated (unit) tests:** one expectation per example, no exceptions.

```ruby
it { is_expected.to respond_with_content_type(:json) }
it { is_expected.to assign_to(:resource) }
```

**Integration tests (with DB or external services):** it's fine to group multiple expectations to avoid repeated setup cost.

```ruby
it 'creates the resource' do
  expect(response).to respond_with_content_type(:json)
  expect(response).to assign_to(:resource)
end
```

---

## 5. Test all possible cases

Don't forget **edge cases** and **invalid cases**. Think through every possible input.

```ruby
# Bad
it 'shows the resource'

# Good
describe '#destroy' do
  context 'when the resource exists' do
    it 'responds with 200'
    it 'shows the resource'
  end

  context 'when the resource does not exist' do
    it 'responds with 404'
  end

  context 'when the resource does not belong to the user' do
    it 'responds with 404'
  end
end
```

---

## 6. Use `expect` syntax (never `should`)

In new projects, always use `expect`. Configure RSpec to accept only this syntax.

```ruby
# Bad
it 'creates the resource' do
  response.should respond_with_content_type(:json)
end

# Good
it 'creates the resource' do
  expect(response).to respond_with_content_type(:json)
end
```

For one-liner expectations or implicit subject, use `is_expected.to`:

```ruby
# Bad
context 'when invalid' do
  it { should respond_with 422 }
end

# Good
context 'when invalid' do
  it { is_expected.to respond_with 422 }
end
```

Recommended configuration in `spec_helper.rb`:

```ruby
RSpec.configure do |config|
  config.expect_with :rspec do |c|
    c.syntax = :expect
  end
end
```

---

## 7. Use `subject`

If you have multiple tests on the same object, use `subject{}` to avoid repeating yourself.

```ruby
# Bad
it { expect(assigns('message')).to match /was born in Billyville/ }

# Good
subject { assigns('message') }
it { is_expected.to match /was born in Billyville/ }
```

You can also use a named `subject`:

```ruby
subject(:hero) { Hero.first }
it "carries a sword" do
  expect(hero.equipment).to include "sword"
end
```

---

## 8. Use `let` and `let!`

Instead of instance variables in `before` blocks, use `let`. It loads lazily (only when used) and is cached during the test.

```ruby
# Bad
describe '#type_id' do
  before { @resource = FactoryBot.create :device }
  before { @type     = Type.find @resource.type_id }

  it 'assigns the type_id field' do
    expect(@resource.type_id).to eq(@type.id)
  end
end

# Good
describe '#type_id' do
  let(:resource) { FactoryBot.create :device }
  let(:type)     { Type.find resource.type_id }

  it 'assigns the type_id field' do
    expect(resource.type_id).to eq(type.id)
  end
end
```

Use `let!` when you need the variable to be defined **immediately** (for example, to populate the database before the test).

---

## 9. Don't overuse mocks

As a general rule, **test real behavior** whenever possible. Mocks make tests faster but also more fragile and harder to maintain.

Use mocks only when necessary (external services, hard-to-reproduce cases):

```ruby
context "when the resource is not found" do
  before do
    allow(Resource).to receive(:where).with(created_from: params[:id])
      .and_return(false)
  end

  it { is_expected.to respond_with 404 }
end
```

---

## 10. Create only the data you need

Slow test suites are usually the result of creating too much data. Create only what's strictly necessary.

```ruby
describe "User" do
  describe ".top" do
    before { FactoryBot.create_list(:user, 3) }
    it { expect(User.top(2)).to have(2).item }
  end
end
```

---

## 11. Use factories, not fixtures

Fixtures are hard to maintain. Use **FactoryBot** to create test data in a clear and concise way.

```ruby
# Bad
user = User.create(
  name: 'Genoveffa',
  surname: 'Piccolina',
  city: 'Billyville',
  birth: 'August 17 1982',
  active: true
)

# Good
user = FactoryBot.create :user
```

> For pure unit tests, ideally you shouldn't need factories or fixtures at all — put domain logic in libraries that can be tested without expensive setup.

---

## 12. Use readable matchers

Prefer expressive RSpec matchers that make the test easy to read.

```ruby
# Bad
lambda { model.save! }.to raise_error Mongoid::Errors::DocumentNotFound

# Good
expect { model.save! }.to raise_error Mongoid::Errors::DocumentNotFound
```

Check the [matchers available in RSpec](https://rspec.info/features/3-12/rspec-expectations/built-in-matchers/) before writing custom logic.

---

## 13. Use shared examples

When there's repeated test logic, extract it into **shared examples** to avoid repeating yourself.

```ruby
# Bad — pagination, search, and filter logic duplicated in every spec

# Good
describe 'GET /devices' do
  let!(:resource) { FactoryBot.create :device, created_from: user.id }
  let!(:uri)      { '/devices' }

  it_behaves_like 'a listable resource'
  it_behaves_like 'a paginable resource'
  it_behaves_like 'a searchable resource'
  it_behaves_like 'a filterable list'
end
```

---

## 14. Test what the user sees

Prioritize **integration tests** (with RSpec + Capybara) over controller tests. Test the app's real behavior from the user's perspective.

- Model tests cover business logic
- Integration tests cover complete flows
- Controller tests are an extra step that's usually not necessary

---

## 15. Don't use `should` in descriptions

Describe behavior in **third person, present tense**. The `should` is implicit in RSpec.

```ruby
# Bad
it 'should not change timings' do
  consumption.occur_at.should == valid.occur_at
end

# Good
it 'does not change timings' do
  expect(consumption.occur_at).to eq(valid.occur_at)
end
```

---

## 16. Stub external HTTP requests

For external services, use **webmock** or **VCR** instead of making real requests.

```ruby
context "with unauthorized access" do
  let(:uri) { 'http://api.example.com/types' }
  before    { stub_request(:get, uri).to_return(status: 401, body: fixture('401.json')) }

  it "shows an access denied notification" do
    page.driver.get uri
    expect(page).to have_content 'Access denied'
  end
end
```

---

## Quick summary

| Practice | Rule |
|---|---|
| Naming | `.method` (class), `#method` (instance) |
| Contexts | Start with "when", "with", "without" |
| Descriptions | Under 40 characters |
| Expectations | One per test (unit), several OK in integration |
| Syntax | `expect(...)` and `is_expected.to` — never `should` |
| Variables | `let`/`let!` instead of `before` + `@variable` |
| Data | Only what's needed, factories > fixtures |
| Duplication | Shared examples for repeated logic |
| External HTTP | Stub it with webmock/VCR |
