  gem 'shoulda-matchers'
  gem 'rails-controller-testing'

Add the below to the rails_helper config.
```
RSpec.configure do |config|
  config.include Devise::Test::ControllerHelpers, type: :controller
  config.include Shoulda::Matchers::ActiveRecord, type: :model
end
```
When using Devise the routing is hidden form RSpec by default. To access it.
```
RSpec.describe Users::RegistrationsController, type: :controller do
  let(:valid_attributes) {
    { name: 'Bob',
    email: 'bob@bob.com',
    password: '123456',
    password_confirmation: '123456' }
  }

  describe "POST #create" do
-------------------
    before do
      @request.env["devise.mapping"] = Devise.mappings[:user]
    end
 ------------------
    context "with valid params" do
      it "creates a new User" do
        expect {
          post :create, params: {user: valid_attributes}
        }.to change(User, :count).by(1)
      end
    end
  end
end
```