# A sample Gemfile
source "https://rubygems.org"

gem 'activesupport', '~> 8.0.5', '>= 8.0.5.2'
gem 'httparty'

group :development, :test, :ci do
  gem 'rubocop', require: false
  gem 'rubocop-rspec', require: false
  gem 'rspec'
  gem "vcr"
  gem "webmock"
  # activesupport 8.0 allows minitest 6, which pulls in prism; this repo tests with RSpec,
  # so keep minitest on 5.x rather than resolving fresh, unneeded gems.
  gem 'minitest', '~> 5.27'
end

group :test do
  gem 'rspec_junit_formatter', '0.4.1'
  gem 'simplecov', require: false
  gem 'pry'
end
