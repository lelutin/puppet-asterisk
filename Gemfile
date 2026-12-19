source 'https://rubygems.org'

gem 'rake'

gem 'openvox', ENV.fetch('OPENVOX_VERSION', [">= 7.0.0", "< 10"]), :require => false

group :tests do
  # This draws in rubocop and other useful gems for puppet tests
  if ENV['OPENVOX_VERSION'] == '~> 9.0' or ENV['OPENVOX_VERSION'].nil?
    gem 'voxpupuli-test', '~> 15.0.0'
  else
    gem 'voxpupuli-test', '~> 15.0.0'
  end
  # Use info from metadata.json for tests
  gem 'puppet_metadata', '< 7.0'
end

group :docs do
  gem 'puppet-strings', '< 6.0.0'
end
