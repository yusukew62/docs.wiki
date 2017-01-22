## 環境構築から動作確認まで

### 環境構築

ruby, rubygemsをインストール

以下で自動的にruby も入る
```bash
# yum install rubygems
# ruby -v      
ruby 1.8.7 (2013-06-27 patchlevel 374) [x86_64-linux]
# gem -v
1.3.7
```
serverspec をインストール  
結構時間がかかる  
インストール結果が標準出力されるまでが長い
```bash
# gem install serverspec
```
rakeをインストール
```bash
# gem install rake
# rake -V
rake, version 10.4.2
```
serverspec-init の実行
```bash
# serverspec-init 
Select OS type:

  1) UN*X
  2) Windows

Select number: 1

Select a backend type:

  1) SSH
  2) Exec (local)

Select number: 1

Vagrant instance y/n: n
Input target host name: stywdev002
 + spec/
 + spec/stywdev002/
 + spec/stywdev002/sample_spec.rb
 + spec/spec_helper.rb
 + Rakefile
 + .rspec
```
sampleの実行
```bash 
 spec/stywdev002/sample_spec.rb　に require 'rubygems'　を１行目に記載する
# rake
```
 
### エラーと対処

rakeを実行時に rubygems が見つからない
```text
require 'rubygems' を記載して回避
```
rake 実行時にユーザ名が root となってしまう（SSHログインユーザが root）
```text
.ssh/config の接続先ホストに User ansible を記載して回避
```
rake 実行時に 'set :request_pty, true' を書けと怒られる
```bash
$ rake
/usr/bin/ruby -I/usr/lib/ruby/gems/1.8/gems/rspec-support-3.3.0/lib:/usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/exe/rspec --pattern spec/stywdev002/\*_spec.rb
Text will be echoed in the clear. Please install the HighLine or Termios libraries to suppress echoed text.
ansible@192.168.1.20's password:パスワード
Please write "set :request_pty, true" in your spec_helper.rb or other appropriate file.
/usr/bin/ruby -I/usr/lib/ruby/gems/1.8/gems/rspec-support-3.3.0/lib:/usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/exe/rspec --pattern spec/stywdev002/\*_spec.rb failed
```
```text
spec_helper.rb に記載
```
sudo password を入れろと怒られる
```bash
$ rake
/usr/bin/ruby -I/usr/lib/ruby/gems/1.8/gems/rspec-support-3.3.0/lib:/usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/exe/rspec --pattern spec/stywdev002/\*_spec.rb
Text will be echoed in the clear. Please install the HighLine or Termios libraries to suppress echoed text.
ansible@192.168.1.20's password:パスワード
Wrong sudo password! Please confirm your password.
/usr/bin/ruby -I/usr/lib/ruby/gems/1.8/gems/rspec-support-3.3.0/lib:/usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/exe/rspec --pattern spec/stywdev002/\*_spec.rb failed
```
```text
export ASK_SUDO_PASSWORD=パスワード で回避
```
highline がインストールされてないとエラー
```bash
$ rake
/usr/bin/ruby -I/usr/lib/ruby/gems/1.8/gems/rspec-support-3.3.0/lib:/usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/exe/rspec --pattern spec/stywdev002/\*_spec.rb
/var/tmp/spec/spec_helper.rb:10: highline is not available. Try installing it. (RuntimeError)
from /usr/lib/ruby/site_ruby/1.8/rubygems/custom_require.rb:31:in `gem_original_require'
from /usr/lib/ruby/site_ruby/1.8/rubygems/custom_require.rb:31:in `require'
from /var/tmp/spec/stywdev002/sample_spec.rb:2
from /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib/rspec/core/configuration.rb:1327:in `load'
from /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib/rspec/core/configuration.rb:1327:in `load_spec_files'
from /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib/rspec/core/configuration.rb:1325:in `each'
from /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib/rspec/core/configuration.rb:1325:in `load_spec_files'
from /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib/rspec/core/runner.rb:102:in `setup'
from /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib/rspec/core/runner.rb:88:in `run'
from /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib/rspec/core/runner.rb:73:in `run'
from /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib/rspec/core/runner.rb:41:in `invoke'
from /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/exe/rspec:4
/usr/bin/ruby -I/usr/lib/ruby/gems/1.8/gems/rspec-support-3.3.0/lib:/usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/lib /usr/lib/ruby/gems/1.8/gems/rspec-core-3.3.1/exe/rspec --pattern spec/stywdev002/\*_spec.rb failed
```
```text
gem install highline でインストールして回避
```

### サンプルテストコード

```ruby
require 'spec_helper'
require 'infrataster/rspec'

#####################
#System
#####################
# be_mounted
describe file('/') do
    it { should be_mounted }
end
# be_reachable
describe host('stywdev003') do
    it { should be_reachable }
    it { should be_reachable.with( :port => 3128, :proto => 'tcp' ) }
    it { should be_reachable.with( :port => 14022, :proto => 'tcp' )}
end
# interface 'eth0'
describe interface('eth0') do
    it { should exist }
    it { should be_up }
    it { should have_ipv4_address("192.168.1.20") }
end
# interface 'eth1'
describe interface('eth1') do
    it { should exist }
    it { should be_up }
    it { should have_ipv4_address("x.x.x.x") }
end
####################
# iptables
####################
describe iptables do
    it { should have_rule('-A RH-Firewall-1-INPUT -p tcp -m tcp --dport 3128 -j ACCEPT') }
    it { should have_rule('-A RH-Firewall-1-INPUT -p tcp -m tcp --dport 14022 -j ACCEPT') }
end
####################
# Kernel Parameter
####################
describe 'Linux kernel parameters' do
    context linux_kernel_parameter('net.ipv4.ip_forward') do
        its(:value) { should eq 0 }
    end
end
####################
# cron
####################
# be_enabled, be_running
describe service('crond'), :if => os[:family] 'redhat' do
    it { should be_enabled }
    it { should be_running }
end
describe file('/etc/cron.d/sysstat') do
    its(:content) { should contain '*/10 * * * * root /usr/lib64/sa/sa1 1 1' }
end
describe cron do
    it { should have_entry('*/10 * * * * root /usr/lib64/sa/sa1 1 1').with_user('root') }
end
####################
# Squid
####################
# be_installed
describe package('squid'), :if => os[:family] 'redhat' do
    it { should be_installed }
end
# be_enabled, be_running
describe service('squid'), :if => os[:family] == 'redhat' do
    it { should be_enabled }
    it { should be_running }
end
# be_listening
describe port(3128) do
    it { should be_listening }
end
# user
describe user('squid') do
    it { should exist }
    it { should belong_to_group 'squid' }
end
# be_file 'squid.conf'
describe file('/etc/squid/squid.conf') do
    it { should be_file }
end
# be_file 'noscan'
describe file('/etc/squid/noscan') do
    it { should be_file }
end
# be_file 'ERR_CANNOT_ACCESS'
describe file('/usr/share/squid/errors/templates/ERR_CANNOT_SCAN') do
    it { should be_file }
end
# exist 'cache.log'
describe file('/var/log/squid/cache.log') do
    it { should exit }
end
describe command('ls -al /') do
    its(:stdout) { should match /bin/ }
end
Infrataster::Server.define(:app) do |server|
    server.address = '192.168.1.20'
end

describe server(:app) do
    describe http('http://192.168.1.20/redmine/') do
        it "responds content including 'home'" do
            expect(response.body).to include('home')
        end
        it "responds as 'text/html'" do
            expect(response.headers['content-type']).to matchmatch(%r{^text/html})
        end
        it "responds as '200'" do
            expect(response.status).to be 200
        end
    end
end

```