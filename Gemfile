source 'https://rubygems.org'

ruby '>= 3.3'

# Development/release tools only; these gems are not shipped in the iOS library.
gem 'cocoapods', '~> 1.17.0'
# Temporary official Core revision allowing patched ActiveSupport 8.0.
# Remove the Git override when CocoaPods ships a compatible Core release.
# https://github.com/CocoaPods/Core/pull/790
gem 'cocoapods-core', git: 'https://github.com/CocoaPods/Core.git', ref: '192be1ad00bc6b5744183bbea4cd4d71e87a8c5b'
gem 'activesupport', '>= 8.0.5.2', '< 8.1'
gem 'addressable', '>= 2.10.0', '< 3'
gem 'concurrent-ruby', '>= 1.3.7', '< 2'
