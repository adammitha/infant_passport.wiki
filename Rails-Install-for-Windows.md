To do ruby shi... things on windows:

1. Rails installer.org ruby version 2.1
2. Run installer
3. Download SSL Cert (https://raw.githubusercontent.com/rubygems/rubygems/master/lib/rubygems/ssl_certs/index.rubygems.org/GlobalSignRootCA.pem)
4. Set Environment variable (control panel -> advanced system settings -> environment variable
SSL_CERT_FILE = *...C:\RailsInstaller\Ruby2.1.0\lib\ruby\2.1.0\rubygems\ssl_certs\GlobalSignRootCA.pem*
5. `gem install bundler`
6. Change to app directory
4. `bundle install --without production`
