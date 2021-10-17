## XMPP Client Side Setup

The following files are required at the client side for communicating through XMPP protocol with Lightweight Cryptographic protocol PRESENT:

- **`authModule.h`** (*Containing SCRUM_SHA-1 Authentication Protocol*)

- **`present_cbc.h`** (*Containing Lightweight Cryptographic Protocol PRESENT*)

- **`xmppclient.c`** (*The basic client module to run the XMPP client-server protocol*)

- **`libxml2`** Package.

  ##### The overall communication procedure is as follows:

  [Diagram of Communication Flow](https://drive.google.com/file/d/1juJrI1_d1pmXLF7Jb_ZUrZzCotrFwbcE/view?usp=sharing)

  In this above communication the message are transfer through a lightweight cryptographic channel which is implemented in **`present_cbc.h`**. The main goal of using this module is to provide the security with using least resources. The messages are encrypting with the help of **`presentCBCencr()`** before sending over the channel and decrypting with the help of **`presentCBCdecr()`** before receiving at the receiver side.

  Here, SCRUM_SHA-1 authentication protocol is used to provide the authentication at the time of message communication. The SCRUM SHA-1 has been used in our protocol as it the better than all other the authentication module that are offered by the XMPP protocol (like: *PLAIN* authentication, *SHA-1* authentication). To structured SCRUM SHA-1 authentication module, we have designed three functions such as (a) **`SCRAM_init()`** is used to initialised the SCRUM authentication process, (b) **`SCRAM_responce_create()`** is used to create the response when after receiving the authentication challenge from the Server and at the end (c) **`Final_Auth_Parse()`** is used to parsing the server signature for completing the authentication process over the communication channel.

  

  To **compile** the client side module:

  ```
  sudo apt install libxml2 libxml2-dev
  
  gcc -w  xmppclient.c -o xmppclient -I/usr/include/libxml2 -lxml2
  ```

  

  To **run** the client side module:

  ```
  ./xmppclient username@localhost password
  ```
  
  
  
  
  
  


