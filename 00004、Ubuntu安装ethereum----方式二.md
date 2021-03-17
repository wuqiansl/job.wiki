~~~shell
sudo apt-get update
sudo apt-get install software-properties-common
sudo add-apt-repository -y ppa:ethereum/ethereum
sudo apt-get update
sudo apt-get install ethereum


# 软连接到挂盘中, /data为挂盘,使用该命令是,/data/EthereumData/下要有.ethereum文件夹, /root文件夹下不能有.ethereum文件夹
ln -s /data/EthereumData/.ethereum /root/.ethereum

# 后台运行同步区块
nohup geth --fast --rpc=1 --rpcaddr 127.0.0.1 --rpcport 7878 --port 31789 --rpcapi "eth,net,web3,personal" &

# 链接ethereum的rpc
geth attach http://127.0.0.1:7878
# 启动geth指定内存
Geth –cache 6144 //1024MB*6G,若不设置，默认128MB
~~~