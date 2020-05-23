# Recover private keys on a corrupted XSN wallet.dat


> ### **Use only as a last resort, if all recovery attempts with XSNCore wallet repair tools have failed.**

We will be using pywallet (https://github.com/jackjack-jj/pywallet) with some code edits so it works on new wallet.dat files.

Tested on Ubuntu 18.04 LTS.

### 1) Open a terminal: CTRL + ALT + T 

### 2) In the terminal, enter this command to update Ubuntu:
```
sudo apt update && sudo apt full-upgrade -y
```

### 3) Enter this command to install the required dependencies:
```
sudo apt install git build-essential python-dev python-twisted python-bsddb3 python-setuptools python-pip
```

### 4) Enter this command to download pywallet:
```
git clone https://github.com/jackjack-jj/pywallet.git
```

### 5) Open the "pywallet" folder. Put a copy of your "wallet.dat" file in the "pywallet" folder

### 6) Open the "pywallet.py" file with the text editor. 

Change line #2111 from:
```
d.update(parse_BlockLocator(vds))
```
to:
```
#d.update(parse_BlockLocator(vds))
```
Then on line #2502, change:
```
json_db['bestblock'] = d['hashes'][0][::-1].encode('hex_codec')
```
to:
```
print("ignored") #json_db['bestblock'] = d['hashes'][0][::-1].encode('hex_codec')
```
Save the edits then close the text editor. 

### 7) Go back to the terminal, enter these commands:
```
cd ~/pywallet

chmod +x pywallet.py

sudo chmod 777 wallet.dat
```

### 8) Enter this command to run pywallet (replace PASSPHRASE by your wallet's password):
```
./pywallet.py --passphrase=PASSPHRASE --dumpwallet --datadir=. --otherversion=76 > walletdump.txt
```

### 9) Open the "walletdump.txt" file with the text editor, you will find a list of your wallet addresses ("addr") and private keys ("sec").

### 10) Extract the private keys from "walletdump.txt":
```
cat walletdump.txt | grep "\"sec\":*" | sed 's/.*: \"//g' | sed 's/\",.*$//g' > privatekeys.txt
```
