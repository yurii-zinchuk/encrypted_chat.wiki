# **Encrypted Chat**
### Description
This is a full description of the discrete math final project.
Our task was to create an encrypted chat, that would enable users to chat with one another securely. Also, we had to develop several algorithms to encrypt messages and several to provide the digital signature of a message. So we had to code these algorithms: RSA, DSA, Rabin Cryptosystem, ECC, and El-Gamal.

### How it works
To start using the messenger, you have to set up the server first. To do this you will need to clone the project to your machine and navigate in terminal to the directory where the files are stored. After that you have to set up the server, where the chat will be managed:
```bash
python3 server.py
```
Once you have your server running, you can run clients:
```bash
python3 client.py
```
Each client requests a username before you will be able to enter the chat. Also, clients have a GUI that makes messenger usage nice and comfortable.
Once you are in the chat, you can write messages in the box at the bottom and send them using the "Send" button or just by hitting "Enter" on your keyboard. Due to the specifics of encryption in the chat, you can only use the English alphabet, numbers and basic punctuation in your messages.