# NETWORKWALLS-TESTIMONY-B083-WK1-PMX-Wireshark-project-module-extra-
wireshark project module week1
this is my first week of cybersecurity internship,and we planned how to use wireshark-lab3-finding attacker ip

first we tried showin how may packets were displayed after we login into the windows system using wireshark-
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 11-41-25.png" alt="captruing packets with wireshark" width="400">
then second we tried to show the tcp connections being displayed
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 11-52-49.png" alt="showing tcp connections being displayed" width="400">
then third,we tried to find the attacker ip address,we applied tcp.flags.syn==1 in the filter in wireshark
<img src="Screenshot From 2026-11-10 11-56-12.png" alt="showing atttacker ip addresss" width="400">
then fourth to find the target of the attacke ip address we did this ,check the destination that the source is trying to reach
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 11-59-43.png" alt="showing the target ip address" width="400">
then fifth, to find the port that occur the most,check the source port
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 12-03-06.png" alt="checking the port that occurs the most" width="400">
then sixth,we tried to find how many different ports the attacker tried on the target,attacker tried 39 different ports on the target
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 12-13-36.png" alt="showing different prots being tried on the target" width="400">
then seventh to show th ports that are open on the server we applied this to the filter on wireshark,tcp.flags.syn == 1 && tcp.flags.ack == 1 && ip.src == victim ip address
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 12-15-43.png" alt="shwoing severs that are open on the port" width="400">
then eight,we find the flag that it sends back for a closed port,to do that we did tcp.flags.reset == 1 && tcp.flags.ack == 1&& ip.src == 192.168.10.20
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 12-24-22.png" alt="finding flags for closed ports" width="400">
then ninth,we tried to find number of ports that were closed which is 37
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 12-26-35.png" alt="finding number of ports that were closed" width="400">
then lastly,we were asked whick kind of attack is this which is port scan is the attack
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 12-28-47.png" alt="knowing whick kind of attack"
  then we tried following tcp stream
 
  then we also tried following lab4- tcp stream
firstly we tried to find a traffic web that is on port 80 or 443,and we als find a computer that is using plain text on different port
we had to go statistics in wirehsark and follow the conversation to do this
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 13-41-37.png" alt="finding a computer that is using plain text" width="400">
then we since we know the chat uses tcp port 500,now we tried finding which ip address statred the chat,we had to do tcp,port==5000 in wiresharkfilter
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 13-44-17.png" alt="finding the ip address that started the chat" width="400">
then next we tried following the chat,w had to  folllow the tcp stream of a packet that has length above 0,we had to filter for http,then had to click follow tcp stream on a packet,we h=found the tcpstream number which is 5
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 13-53-09.png" alt="following tcp stream of a chqat" width="400">
then we tried finding how many bytes the conversation showed,we had to check the bytes under that tcp stream we followed the conversation
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 13-59-37.png" alt="tried finding the bytes  of a conversation" width="400">
then we tried finding for the first name of the staff that asks for help,which we can see in the conversation
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 14-09-02.png" alt="finding the first staff that starts the conversation" width="400">
then next we tried finding the drive name the staff could not open
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 14-09-58.png" alt="finding name of drive" width="400">
then next we tried findign the temporary password given
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-10 14-12-47.png" alt="finding temporary password given" width="400">

then next we tried following lab5- tcp stream part 2
first we tried finding the ip address of the laptop that serached for the website
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 12-44-24.png" alt="finding ip address of laptop" width="400">

second,we tried finding for dnws server ip ,which is in the destination path
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 12-44-24.png" alt="finding the dns ip" width="400">
then third,we tried finding the name being ssent in the sever client hello,using tls.handshake.type==1
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 13-04-17.png" alt="finding the name which the tls sever client says" width="400">
then fourt,we tried finding the sourced port used for secure connection,check the source port
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 13-09-17.png" alt="finding port used for seucre connection" width="400">
then fifth we tried finding the tls version which the website uses
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 13-09-17.png" alt="finding tls version a website uses" width="400">
then sixthwe tried finding the different ip address the website brought,this is also under the dns query
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 13-46-30.png" alt="finding different ip address the website" width="400">
 
 lab6-finding http plain text credentials
 first we tried to find the tco stream of the old portal a staff signed into ,we had to filter for http in the settings first and click on the on ethat has post /login/html
 <img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 13-51-34.png" alt="finding for tcp stream number" width="400">
 then secondly we tried to find th e protocl the staff used to sign in which is http
 <img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 13-54-44.png" alt="finding the protocol used for sign in" width="400">  
  then thirdly we tried to find the http version the browswr used ofr the sign in which u can see is http 1.1
 <img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-11-48.png" alt="finding the protocol used for sign in" width="400">
 then fourth,we tried checking for which web browser he use which u can see in the user agent field
 <img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-11-48.png" alt="finding the protocol used for sign in" width="400">
 then fifth,we tried to finding fo rthe hostname on the portal ,which u can see after the get /login
 <img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-11-48.png" alt="finding the protocol used for sign in" width="400">
 thne sixth,we tried for finding the wbeserver that runs the portal which is in ur server field
 <img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-11-48.png" alt="finding the protocol used for sign in" width="400">
 then seveth,we tried finding for the http method that sent the username and password to the server
 <img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-11-48.png" alt="finding the protocol used for sign in" width="400">
then eight,we tried finding how many times he tried to sign in which is twice if u check the two post request form
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-11-48.png" alt="finding the protocol used for sign in" width="400">
then ninth,we tried finding for the correct username which is waqas.karim
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-11-48.png" alt="finding the protocol used for sign in" width="400">
then tenth,we tried to ifnd the correct password,which u cna see after u follow the tcp strema of the of the post login form
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-11-48.png" alt="finding the tcp stream" width="400">

lab7-we tried catching brute force attacker
first we tried finding for a hidden note when a staff opened three pages,and we tried finding the tcp stream number that has it,to do this we needed to filter for http first,then follow each tcp stream of each packets being sent,right click on a packet to do this
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-19-48.png" alt="finding for tcp stream number" width="400">
secondly we tried finding the page that has the hidden note which is staff.html
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-21-55.png" alt="finding page that has hidden note" width="400">
thirdly we tried to find the hostname of the company,which is aleready in front of hostname
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-23-46.png" alt="finding hostname" width="400">
fourth,we tried finding the web server software taht sent the page
<img  src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-26-21.png" alt="finding name of server software" width="400">
fifth,we tried finding for the website the user used
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-27-28.png" alt="finding name of website" width="400">
sixth,we tried finding the http verison did the browser use
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-28-37.png" alt="finding http version of a website" width="400">
sevneth,we tried finding the ip address that is in the hidden note as a backup server
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-29-38.png" alt="finding hidden ip address" width="400">
eight,we tried finding for access code written in the note
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-32-13.png" alt="Finding access code" width="400">


first,we tried catching the call scammer .filter for rtp first,first we have to go to telephony and press voip calls
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-39-42.png" alt="finding name of the person that answered the call" width="400">
secondly we tried finding how many calls did wireshark capture,which is 1
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-41-47.png" alt="finding how many calls captured" width="400">
thirdly,we tried finding how long the call lasted
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-43-55.png" alt="finding duration of call" width="400">
fourth,we tried finding for sip method that starts a call which u can see in the comment side
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-45-58.png" alt="Finding sip  method that start a call" width="400">
fifth,we tried finding who is callling ,we filter for sip and the check under the sip and message header
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-51-44.png" alt="finding who is calling" width="400">
sixth,we tried finding for the ip address of the person that called
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-53-37.png" alt="finding ip address of the person that called first" width="400">
seventh,we tried finding the codec that carried the voice,we have click on one rtp packet and look at the payload type
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 14-57-35.png" alt="finding paylaod type" width="400">
eight,we tried finding how many rtp pakcte carried the voice which is 804
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 15-03-57.png" alt="finding number of packets" width="400">
ninth,we tried finding for the expiry date which the user already said on the call
<img src="/home/testimonyuji/Pictures/Screenshots/Screenshot From 2026-11-28 15-05-26.png" alt="Finding expiry date" width="400">
tenth,we tried finding for the card numbe rbeing said on call,listen to the voip call when u press telephony
<img width="1366" height="768" alt="Screenshot From 2026-11-28 15-07-16" src="https://github.com/user-attachments/assets/c2add235-db59-4f85-a0ba-7264cb6578c0" />

 

  
  width="400">

