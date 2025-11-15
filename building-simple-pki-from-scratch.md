## 一、创建项目目录结构
登录到你的阿里云服务器
```bash

# 创建专门学习证书的目录
mkdir -p /root/cert_tutorial
cd /root/cert_tutorial
# 创建目录结构
mkdir -p scripts certs/nodes/node0/conf certs/nodes/node1/conf certs/sdk certs/ca

```

![[Pasted image 20251114185206.png]]
## 二、创建证书管理脚本
```bash

# 进入脚本目录
cd /root/cert_tutorial/scripts
# 使用vim创建脚本文件（如果你不熟悉vim，可以用 nano）
vim cert_manager.sh

```
  
**如果你不熟悉vim，下面是基本操作：**
- 按 `i` 进入编辑模式
- 粘贴或输入代码 
- 按 `Esc` 退出编辑模式
- 输入 `:wq` 保存并退出

vim:
### 1. 基础设置和颜色输出

```bash

#!/bin/bash 
# 证书管理脚本 - 学习版
# 设置基础目录
BASE_DIR="/root/cert_tutorial/certs"
CA_DIR="$BASE_DIR/ca"
NODE0_DIR="$BASE_DIR/nodes/node0/conf"
NODE1_DIR="$BASE_DIR/nodes/node1/conf"
SDK_DIR="$BASE_DIR/sdk"

```
- 设置证书存储的基础目录结构
- CA 证书、节点证书、SDK 证书分别存放在不同目录

```bash

# 创建颜色输出函数
green_echo() {
    echo -e "\033[32m[INFO] $1\033[0m"
}

yellow_echo() {
    echo -e "\033[33m[WARN] $1\033[0m"
}

red_echo() {
    echo -e "\033[31m[ERROR] $1\033[0m"
}

```
- 定义彩色输出函数，使脚本输出更易读
- 绿色用于信息，黄色用于警告，红色用于错误

### 2. 帮助信息

```bash

# 创建颜色输出函数
show_help() {
    echo "=== FISCO BCOS 证书管理脚本 ==="
    echo "用法: $0 [命令]"
    echo ""
    echo "可用命令:"
    echo "  init       - 初始化CA证书"
    echo "  nodes      - 为所有节点生成证书"
    echo "  sdk        - 生成SDK证书"
    echo "  verify     - 验证所有证书"
    echo "  info       - 显示证书信息"
    echo "  all        - 执行所有步骤(init -> nodes -> sdk -> verify)"
}

```
- 提供脚本使用说明
- 列出所有可用命令及其功能

### 3. CA 证书初始化

```bash

# 初始化CA证书
init_ca() {
    green_echo "开始初始化CA证书..."
    
    mkdir -p "$CA_DIR"
    
    # 生成CA私钥
    green_echo "生成CA私钥..."
    openssl genrsa -out "$CA_DIR/ca.key" 2048
    
    # 设置私钥权限
    chmod 600 "$CA_DIR/ca.key"
    
    # 生成CA证书
    green_echo "生成CA证书..."
    openssl req -new -x509 -key "$CA_DIR/ca.key" -out "$CA_DIR/ca.crt" -days 3650 \
        -subj "/C=CN/ST=Beijing/L=Beijing/O=MyCompany/OU=Blockchain/CN=MyRootCA"
        
        green_echo "CA证书初始化完成!" 
        echo "CA私钥: $CA_DIR/ca.key" 
        echo "CA证书: $CA_DIR/ca.crt"
}

```
运行这个函数后会生成：

- **私钥文件**：`/root/cert_tutorial/certs/ca/ca.key`（受保护的）
- **证书文件**：`/root/cert_tutorial/certs/ca/ca.crt`（可公开分发）

### 4. 节点证书生成

```bash

# 为节点生成证书 
generate_node_certs() { green_echo "开始生成节点证书..."
 
# 为node0生成证书
generate_single_node_cert "node0" "$NODE0_DIR" 

# 为node1生成证书 
generate_single_node_cert "node1" "$NODE1_DIR" green_echo "节点证书生成完成!" } 

# 为单个节点生成证书
generate_single_node_cert() { local node_name=$1 local node_dir=$2 green_echo "为节点 $node_name 生成证书..." 
 
# 创建目录 mkdir -p "$node_dir" 
# 生成节点私钥 
openssl genrsa -out "$node_dir/$node_name.key" 2048 chmod 600 "$node_dir/$node_name.key" 
 
# 生成证书签名请求 
openssl req -new -key "$node_dir/$node_name.key" -out "$node_dir/$node_name.csr" \ -subj "/C=CN/ST=Beijing/L=Beijing/O=MyCompany/OU=Blockchain/CN=$node_name"
   
# 使用CA签名生成证书 
openssl x509 -req -in "$node_dir/$node_name.csr" \ -CA "$CA_DIR/ca.crt" -CAkey "$CA_DIR/ca.key" -CAcreateserial \ -out "$node_dir/$node_name.crt" -days 3650 

# 复制CA证书到节点目录 
cp "$CA_DIR/ca.crt" "$node_dir/"
   
# 清理临时文件
rm -f "$node_dir/$node_name.csr" green_echo "节点 $node_name 证书生成完成!" }

```
- `-CAcreateserial` 创建证书序列号文件

### 5.SDK证书生成
```bash

# 生成SDK证书 
generate_sdk_cert() {
 green_echo "开始生成SDK证书..." 
 
# 创建目录
 mkdir -p "$SDK_DIR" 
 
 # 生成SDK私钥 
 openssl genrsa -out "$SDK_DIR/sdk.key" 2048 chmod 600 "$SDK_DIR/sdk.key" 
 
 # 生成证书签名请求 
 openssl req -new -key "$SDK_DIR/sdk.key" -out "$SDK_DIR/sdk.csr" \ -subj "/C=CN/ST=Beijing/L=Beijing/O=MyCompany/OU=Blockchain/CN=MySDK" 
 
 # 使用CA签名生成证书 
 openssl x509 -req -in "$SDK_DIR/sdk.csr" \ -CA "$CA_DIR/ca.crt" -CAkey "$CA_DIR/ca.key" -CAcreateserial \ -out "$SDK_DIR/sdk.crt" -days 3650 
 
 # 复制CA证书到SDK目录
  cp "$CA_DIR/ca.crt" "$SDK_DIR/" 
  
  # 清理临时文件 
  rm -f "$SDK_DIR/sdk.csr" green_echo "SDK证书生成完成!" 
  }
  
```

### 5. 证书验证

```bash

verify_single_cert() {
    local name=$1
    local cert_file=$2
    local key_file=$3
    
    green_echo "验证$name证书..." 
    if [[ ! -f "$cert_file" ]]; then 
     red_echo "✗ $name 证书文件不存在: $cert_file" 
     return 
    fi 
    
    if [[ ! -f "$key_file" ]]; then
      red_echo "✗ $name 私钥文件不存在: $key_file"
      return 
    fi
      
    # 验证证书格式
    openssl x509 -in "$cert_file" -text -noout > /dev/null 2>&1
    
    if [ $? -eq 0 ]; then
     green_echo " ✓ $name 证书格式正确" 
    else
     red_echo " ✗ $name 证书格式错误" 
    fi
    
    # 验证证书和私钥是否匹配
    local cert_md5=$(openssl x509 -noout -modulus -in "$cert_file" | openssl md5)
    local key_md5=$(openssl rsa -noout -modulus -in "$key_file" | openssl md5)
    
    if [ "$cert_md5" = "$key_md5" ]; then
     green_echo " ✓ $name 证书和私钥匹配" 
    else
     red_echo " ✗ $name 证书和私钥不匹配"
    fi
    
     # 验证证书链
    openssl verify -CAfile "$CA_DIR/ca.crt" "$cert_file" > /dev/null 2>&1
    
    if [ $? -eq 0 ]; then
     green_echo " ✓ $name 证书链验证通过" 
    else 
     red_echo " ✗ $name 证书链验证失败"
    fi
}

```
###  7.显示证书信息并执行步骤
```bash

# 显示证书信息
 show_cert_info() { 
 green_echo "=== 证书信息 ==="
 
 echo "" 
 green_echo "CA证书:"
 openssl x509 -in "$CA_DIR/ca.crt" -noout -subject -issuer -dates
 
 echo ""
 green_echo "节点0证书:"
 if [ -f "$NODE0_DIR/node0.crt" ]; then 
  openssl x509 -in "$NODE0_DIR/node0.crt" -noout -subject -issuer -dates
 else
  red_echo "节点0证书不存在" 
 fi 

  echo ""
  green_echo "SDK证书:" 
  if [ -f "$SDK_DIR/sdk.crt" ]; then 
   openssl x509 -in "$SDK_DIR/sdk.crt" -noout -subject -issuer -dates 
  else
   red_echo "SDK证书不存在" 
  fi 
  } 
  
  # 执行所有步骤 
  do_all() { 
  init_ca 
  generate_node_certs 
  generate_sdk_cert 
  verify_certs 
  show_cert_info 
  }
  
```
### 6. 主控制逻辑

```bash
main() {
    if [ $# -eq 0 ]; then
        show_help
        exit 1
    fi
    
    case $1 in
        "init")
            init_ca
            ;;
        "nodes")
            generate_node_certs
            ;;
        "all")
            do_all
            ;;
    esac
}

main "$@"

```
- 处理命令行参数
- 根据输入命令调用相应函数
- `$@` 表示将所有参数传递给 main 函数

## 三、给脚本添加执行权限并运行

```bash

# 回到脚本目录
cd /root/cert_tutorial/scripts

# 给脚本添加执行权限
chmod +x cert_manager.sh

# 查看脚本帮助
./cert_manager.sh

# 一键生成所有证书！
./cert_manager.sh all

```
![[Pasted image 20251114195459.png]]
## 四、查看生成的结果

```bash

# 查看生成的证书文件结构
find /root/cert_tutorial/certs -type f -name "*.crt" -o -name "*.key" | sort

# 查看具体的文件
ls -la /root/cert_tutorial/certs/ca/
ls -la /root/cert_tutorial/certs/nodes/node0/conf/
ls -la /root/cert_tutorial/certs/sdk/

```
证书文件结构：
![[Pasted image 20251114185716.png]]
查看具体文件：
![[Pasted image 20251114185829.png]]
## 五、创建证书检查脚本
再创建一个有用的检查脚本：

```bash

# 创建检查脚本
vim /root/cert_tutorial/scripts/cert_checker.sh

```

vim：
### 1.基础设置
```bash

#!/bin/bash
# 证书检查脚本
BASE_DIR="/root/cert_tutorial/certs"

```
- `#!/bin/bash`：指定使用bash shell执行此脚本
- `BASE_DIR`：设置证书存储的基础目录路径

### 2.文件检查函数
```bash

echo "=== 证书文件检查 ===" 
echo ""

check_file() {
    local file=$1
    if [ -f "$file" ]; then
        echo "✓ $(basename $file) - 存在"
        if [[ $file == *.key ]]; then
            local perm=$(stat -c "%a" "$file")
            if [ "$perm" = "600" ]; then
                echo "  权限: $perm ✓"
            else
                echo "  权限: $perm ✗ (应该是600)"
            fi
        fi
    else
        echo "✗ $(basename $file) - 缺失"
    fi
}

```

### 3.检查各目录文件
```bash

echo "CA目录:"
check_file "$BASE_DIR/ca/ca.crt"
check_file "$BASE_DIR/ca/ca.key"

echo ""
echo "节点0目录:"
check_file "$BASE_DIR/nodes/node0/conf/node0.crt"
check_file "$BASE_DIR/nodes/node0/conf/node0.key"

echo ""
echo "SDK目录:"
check_file "$BASE_DIR/sdk/ca.crt"
check_file "$BASE_DIR/sdk/sdk.crt"
check_file "$BASE_DIR/sdk/sdk.key"

```
这部分依次检查：
1. **CA证书**：根证书和私钥
2. **节点证书**：节点0的证书和私钥  
3. **SDK证书**：SDK需要的所有证书文件

### 4.证书有效期检查
```bash

echo ""
echo "=== 证书有效期检查 ==="
for cert in $(find $BASE_DIR -name "*.crt"); do
    echo ""
    echo "证书: $cert"
    openssl x509 -in "$cert" -noout -subject -dates 2>/dev/null | grep -E "subject=|notBefore=|notAfter="
done

```
这部分：
- 使用`find`命令查找所有`.crt`证书文件
- 对每个证书使用`openssl x509`命令检查：
  - `subject=`：证书主题（拥有者信息）
  - `notBefore=`：证书生效时间
  - `notAfter=`：证书过期时间

### 执行脚本
```bash

chmod +x cert_checker.sh  # 给脚本添加执行权限
./cert_checker.sh         # 运行脚本

```
![[Pasted image 20251114190102.png]]
![[Pasted image 20251114190136.png]]
这个脚本帮你快速验证证书生成是否完整、权限是否正确、证书是否在有效期内。