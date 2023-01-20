## How to run Apollo on SORA2/3

In this document, you can learn how to run your Apollo application on SORA2/3.

### 1. Getting Authorization for connecting server

You first need to have authorization to access SORA2/3. 

#### Getting ICS Account

First, you need to have ICS account. If you already have yours, you can skip this process.

Go to [ICS Account Activation](https://www.ics.uci.edu/~lab/students/acct_activate.php), and create your account. If you have problems, ask it to helpdesk@ics.uci.edu or your advisor.

#### Request authorization to your advisor

We need additional permission to access SORA 2/3. This requires your advisor's consent, and they should email helpdesk@ics.uci.edu allowing you access.

### 2. Connecting with SORA2/3

#### UCI VPN

You need to have UCI VPN access to connect SORA2/3.([UCI VPN](https://www.oit.uci.edu/services/security/vpn/)) You will see below result, if you succeed to access UCI VPN.

<img width="542" alt="vpn" src="https://user-images.githubusercontent.com/13018877/213805400-899c25b1-c2d4-4b67-96b9-e54ce01cb8bb.png">

#### SSH connection

Now, you are ready to access SORA2/3. Open up your terminal application and run below command.

```shell
$ ssh [ics-username]@sora3.ics.uci.edu # use your own ICS account for [ics-username]
```

Enter your ICS account password and you can connect SORA2/3.

### 3. Running Apollo

Since we are not using `/home/username` directory, move to the `/data/disk02` (ask correct path to your advisor) and create your personal directory.

```
cd /data/disk02
mkdir [your username]
cd [your username]
```

Clone Apollo project to your personal directory.

```
git clone https://github.com/ApolloAuto/apollo
```

