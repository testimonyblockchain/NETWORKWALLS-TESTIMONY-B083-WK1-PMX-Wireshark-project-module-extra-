# NETWORKWALLS-TESTIMONY-B084-WK1-PMX-Wireshark-project-module-extra-
# wireshark project module week1
this is my first week of cybersecurity internship,and we planned how to use wireshark-lab3-finding attacker ip

 # wireshark-lab3-finding attacker ip
first we tried showin how may packets were displayed after we login into the windows system using wireshark-

<img width="1366" height="768" alt="Screenshot From 2026-11-10 11-41-25" src="https://github.com/user-attachments/assets/ce5d5f58-1952-4366-9360-c6adce2faf77" />

then second we tried to show the tcp connections being displayed

<img width="1366" height="768" alt="Screenshot From 2026-11-10 11-52-49" src="https://github.com/user-attachments/assets/cca4a6a1-58b6-4b59-b05e-99ba8f90e151" />

then third,we tried to find the attacker ip address,we applied tcp.flags.syn==1 in the filter in wireshark

<img width="1366" height="768" alt="Screenshot From 2026-11-10 11-56-12" src="https://github.com/user-attachments/assets/70406151-b9ec-4089-87af-5ccc6e35b2ae" />

then fourth to find the target of the attacke ip address we did this ,check the destination that the source is trying to reach

<img width="1366" height="768" alt="Screenshot From 2026-11-10 11-59-43" src="https://github.com/user-attachments/assets/da445035-309e-44b2-9260-4b7826054a68" />

then fifth, to find the port that occur the most,check the source port

<img width="1366" height="768" alt="Screenshot From 2026-11-10 12-03-06" src="https://github.com/user-attachments/assets/df7efe0b-6717-4a6e-b567-111d1b12ba98" />

then sixth,we tried to find how many different ports the attacker tried on the target,attacker tried 39 different ports on the target

<img width="1366" height="768" alt="Screenshot From 2026-11-10 12-13-36" src="https://github.com/user-attachments/assets/ed363548-f3e3-4534-85c5-677476e9b0c5" />

then seventh to show th ports that are open on the server we applied this to the filter on wireshark,tcp.flags.syn == 1 && tcp.flags.ack == 1 && ip.src == victim ip address

<img width="1366" height="768" alt="Screenshot From 2026-11-10 12-15-43" src="https://github.com/user-attachments/assets/5a729db3-cd01-46fc-b898-28be78ea9329" />

then eight,we find the flag that it sends back for a closed port,to do that we did tcp.flags.reset == 1 && tcp.flags.ack == 1&& ip.src == 192.168.10.20

<img width="1366" height="768" alt="Screenshot From 2026-11-10 12-24-22" src="https://github.com/user-attachments/assets/58a0e38c-f84a-4396-9f35-9bf3fc101636" />

then ninth,we tried to find number of ports that were closed which is 37

<img width="1366" height="768" alt="Screenshot From 2026-11-10 12-26-35" src="https://github.com/user-attachments/assets/789cc496-e28a-4818-b268-6bb5c6b67d88" />

then lastly,we were asked whick kind of attack is this which is port scan is the attack

<img width="1366" height="768" alt="Screenshot From 2026-11-10 12-28-47" src="https://github.com/user-attachments/assets/56086ade-78b4-47ba-9efe-3a269268cd7f" />

 
# lab4-  following tcp stream
firstly we tried finding ip address of our laptop

<img width="1366" height="768" alt="Screenshot From 2026-11-28 15-53-01" src="https://github.com/user-attachments/assets/779952a5-81fe-42fa-9a6f-f2d4285565e2" />

secondly we tried to find our dns ip,which is in the destiation port


<img width="1366" height="768" alt="Screenshot From 2026-11-28 12-44-24" src="https://github.com/user-attachments/assets/b87429f2-21e0-4a36-81d1-d7f3b1ec7294" />

then we since we know the chat uses tcp port 500,now we tried finding which ip address statred the chat,we had to do tcp,port==5000 in wiresharkfilter

<img width="1366" height="768" alt="Screenshot From 2026-11-10 13-44-32" src="https://github.com/user-attachments/assets/f4105d88-c85b-473f-9fc6-0b5ea4a49543" />

then next we tried following the chat,w had to  folllow the tcp stream of a packet that has length above 0,we had to filter for http,then had to click follow tcp stream on a packet,we h=found the tcpstream number which is 5

<img width="1366" height="768" alt="Screenshot From 2026-11-10 13-54-20" src="https://github.com/user-attachments/assets/392327ed-d1d7-48a6-b33d-8bf836585a15" />

then we tried finding how many bytes the conversation showed,we had to check the bytes under that tcp stream we followed the conversation


<img width="1366" height="768" alt="Screenshot From 2026-11-10 13-59-37" src="https://github.com/user-attachments/assets/85fa589c-90a9-4650-817d-d863bca9b239" />


then we tried finding for the first name of the staff that asks for help,which we can see in the conversation


<img width="1366" height="768" alt="Screenshot From 2026-11-10 14-09-02" src="https://github.com/user-attachments/assets/c35ec84f-973a-4610-bf8f-20ba95797413" />

then next we tried finding the drive name the staff could not open

<img width="1366" height="768" alt="Screenshot From 2026-11-10 14-09-58" src="https://github.com/user-attachments/assets/0d309e2c-a7ae-4fee-8116-9c2d8c4bd2b5" />


then next we tried finding the temporary password given

<img width="1366" height="768" alt="Screenshot From 2026-11-10 14-12-47" src="https://github.com/user-attachments/assets/119ce773-4c9e-4ff3-8baa-7a19470c753e" />


# lab5- tcp stream part 2

first we tried finding the ip address of the laptop that serached for the website

<img width="1366" height="768" alt="Screenshot From 2026-11-28 12-44-24" src="https://github.com/user-attachments/assets/f3d18448-8a67-41b4-99e4-32bf4d33113e" />


second,we tried finding for dnws server ip ,which is in the destination path

<img width="1366" height="768" alt="Screenshot From 2026-11-28 12-44-24" src="https://github.com/user-attachments/assets/e0c4f9cd-8ede-4c45-9667-dd6520a6593a" />

then third,we tried finding the name being ssent in the sever client hello,using tls.handshake.type==1

<img width="1366" height="768" alt="Screenshot From 2026-11-28 13-04-17" src="https://github.com/user-attachments/assets/ad29b14f-9e5b-43a8-ab96-d30a6512e29f" />

then fourth,we tried finding the sourced port used for secure connection,check the source port

<img width="1366" height="768" alt="Screenshot From 2026-11-28 13-46-30" src="https://github.com/user-attachments/assets/560e11d3-1618-4e51-a17b-d460513fd94f" />

then fifth we tried finding the tls version which the website uses

<img width="1366" height="768" alt="Screenshot From 2026-11-28 12-57-57" src="https://github.com/user-attachments/assets/ba43b4d2-9240-4638-a831-19d6e0fc2401" />

then sixth we tried finding the different ip address the website brought,this is also under the dns query

<img width="1366" height="768" alt="Screenshot From 2026-11-28 12-44-24" src="https://github.com/user-attachments/assets/769b048b-4ca5-439c-b21a-72be686b252e" />


 
# lab6-finding http plain text credentials

 first we tried to find the tco stream of the old portal a staff signed into ,we had to filter for http in the settings first 
and click on the on ethat has post /login/html

 <img width="1366" height="768" alt="Screenshot From 2026-11-28 13-51-34" src="https://github.com/user-attachments/assets/51322474-f272-4c0e-b96d-634c5dd58b74" />

 then secondly we tried to find th e protocl the staff used to sign in which is http
  
  <img width="1366" height="768" alt="Screenshot From 2026-11-28 13-54-44" src="https://github.com/user-attachments/assets/849c1ae2-e529-41c4-809a-79afa7272f25" />

  then thirdly we tried to find the http version the browswr used ofr the sign in which u can see is http 1.1
 
 <img width="1366" height="768" alt="Screenshot From 2026-11-28 15-34-00" src="https://github.com/user-attachments/assets/03c3cc70-0e48-48fb-a005-c8322d5e8c93" />

 then fourth,we tried checking for which web browser he use which u can see in the user agent field
 
 <img width="1366" height="768" alt="Screenshot From 2026-11-28 15-34-27" src="https://github.com/user-attachments/assets/86ddc3f4-b0e8-498b-adb3-11b30d964b71" />

 then fifth,we tried to finding fo rthe hostname on the portal ,which u can see after the get /login
 
 <img width="1366" height="768" alt="Screenshot From 2026-11-28 15-35-06" src="https://github.com/user-attachments/assets/be5f3586-494e-4db1-9bb3-a6745b49ebd8" />

 then sixth,we tried for finding the wbeserver that runs the portal which is in ur server field
 
 <img width="1366" height="768" alt="Screenshot From 2026-11-28 15-35-31" src="https://github.com/user-attachments/assets/6bd01e91-d96c-4f46-a37b-e4233599e3b5" />

 then sevetnth,we tried finding for the http method that sent the username and password to the server

 <img width="1366" height="768" alt="Screenshot From 2026-11-28 15-35-53" src="https://github.com/user-attachments/assets/a2becc1f-7a7b-4623-b48b-edd285f28a68" />

then eight,we tried finding how many times he tried to sign in which is twice if u check the two post request form

<img width="1366" height="768" alt="Screenshot From 2026-11-28 15-36-34" src="https://github.com/user-attachments/assets/d9643711-db1a-4c1a-b670-8004c2a1d4cb" />

then ninth,we tried finding for the correct username which is waqas.karim

<img width="1366" height="768" alt="Screenshot From 2026-11-28 15-36-56" src="https://github.com/user-attachments/assets/e9734636-7856-46e9-9f9d-3b0e17a3159b" />

then tenth,we tried to ifnd the correct password,which u cna see after u follow the tcp stream of the of the post login form

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-11-48" src="https://github.com/user-attachments/assets/8a7121da-028c-4ea7-a3a2-e47ab71b60d8" />


# lab7-we tried catching brute force attacker

first we tried finding for a hidden note when a staff opened three pages,and we tried finding the tcp stream number that has it,to do this we needed to filter for http first,then follow each tcp stream of each packets being sent,right click on a 
packet to do this.

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-19-48" src="https://github.com/user-attachments/assets/fdd51109-a4fc-47c8-be0e-01bf5a0a742e" />

secondly we tried finding the page that has the hidden note which is staff.html

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-21-55" src="https://github.com/user-attachments/assets/0c04514c-37ab-4f05-86a8-143a52c8d13e" />

thirdly we tried to find the hostname of the company,which is aleready in front of hostname

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-23-46" src="https://github.com/user-attachments/assets/7c9c3a98-3781-4b2c-b5f2-5ea1f3584fb7" />

fourth,we tried finding the web server software taht sent the page

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-26-21" src="https://github.com/user-attachments/assets/f534662b-26ba-408e-a32e-0a202a6a79e2" />

fifth,we tried finding for the website the user used
<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-27-28" src="https://github.com/user-attachments/assets/4ea5c1ed-a65b-4789-b569-d58dc6870ccd" />

sixth,we tried finding the http verison did the browser use

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-28-37" src="https://github.com/user-attachments/assets/d8c640d3-356f-485e-aab3-b233e96143fe" />

seenteth,we tried finding the ip address that is in the hidden note as a backup server

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-29-38" src="https://github.com/user-attachments/assets/19bf6478-dd1a-4ab3-b999-9af06ccf93b4" />

eight,we tried finding for access code written in the note

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-32-13" src="https://github.com/user-attachments/assets/81b58001-daa8-4edd-9701-78fdcb77ad8c" />



first,we tried catching the call scammer .filter for rtp first,first we have to go to telephony and press voip calls

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-39-42" src="https://github.com/user-attachments/assets/7fe2bd50-bbb1-4414-91da-c0fa84465e67" />


secondly we tried finding how many calls did wireshark capture,which is 1

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-41-47" src="https://github.com/user-attachments/assets/0bf79f14-4177-4225-a81f-9b95b07bd32c" />

thirdly,we tried finding how long the call lasted

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-43-55" src="https://github.com/user-attachments/assets/97ece6c7-0d10-4444-ba19-76d2487d9d74" />

fourth,we tried finding for sip method that starts a call which u can see in the comment side

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-45-58" src="https://github.com/user-attachments/assets/64f48443-d789-4057-bcc7-8b61bd827edc" />

fifth,we tried finding who is callling ,we filter for sip and the check under the sip and message header

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-51-44" src="https://github.com/user-attachments/assets/57a6466a-3564-4eb4-8ff0-e314ce1712fe" />

sixth,we tried finding for the ip address of the person that called

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-53-37" src="https://github.com/user-attachments/assets/88aa03d8-a8fe-4569-942b-a4d848bcd7b2" />

seventh,we tried finding the codec that carried the voice,we have click on one rtp packet and look at the payload type

<img width="1366" height="768" alt="Screenshot From 2026-11-28 14-57-35" src="https://github.com/user-attachments/assets/cb96a7d8-d196-4371-9491-fde900aebcfc" />

eight,we tried finding how many rtp pakcte carried the voice which is 804

<img width="1366" height="768" alt="Screenshot From 2026-11-28 15-03-57" src="https://github.com/user-attachments/assets/4f65cc60-65f2-452d-b9ff-8c3a6e3a4e19" />

ninth,we tried finding for the expiry date which the user already said on the call

<img width="1366" height="768" alt="Screenshot From 2026-11-28 15-05-26" src="https://github.com/user-attachments/assets/2e49c2dd-6616-4fbb-b06b-7da5966dfbe6" />

tenth,we tried finding for the card numbe rbeing said on call,listen to the voip call when u press telephony

<img width="1366" height="768" alt="Screenshot From 2026-11-28 15-07-16" src="https://github.com/user-attachments/assets/c2add235-db59-4f85-a0ba-7264cb6578c0" />

 

  
  

