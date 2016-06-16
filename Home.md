How to install 
```
#Common setting
set -o vi
sudo rm /etc/localtime
sudo ln -s /usr/share/zoneinfo/Asia/Tokyo /etc/localtime
sudo vi /etc/ssh/sshd_config
# => #(ClientAliveInterval) \d+ -> \\1 15
sudo systemctl restart sshd
sudo yum update -y

# Install elixir
sudo yum install git elixir -y
curl -LOk  http://www.erlang.org/download/otp_src_18.3.tar.gz
tar xzf otp_src_18.3.tar.gz 
cd otp_src_18.3
sudo yum -y install ncurses ncurses-devel openssl openssl-devel gcc-c++ unixODBC unixODBC-devel fop
./configure 
make
sudo make install
cd
git clone https://github.com/elixir-lang/elixir.git
cd elixir
git checkout v1.2
make clean
make clean test
cd ..
sudo mv elixir/ /usr/local/src/
ln -s /usr/local/src/elixir/ /usr/local/elixir
sudo ln -s /usr/local/src/elixir/ /usr/local/elixir
sudo vi /etc/bashrc 
# => export PATH="$PATH:/usr/local/elixir:/usr/local/elixir/bin"
source /etc/bashrc 


# Deploy application
git clone git@github.com:ayamamori/donuts-server.git
cd donuts-server/
mkdir log
mix deps.get
elixir --detached -S mix run -e DonutsServer.tcp_server # => start tcp server
elixir --detached -S mix run -e DonutsServer.udp_server # => start udp server
```