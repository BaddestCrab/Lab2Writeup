## Introduction:
William George  
10/3/2025  
Lab 2

## Executive Summary:
This lab was split into two parts, Lab 2a and 2b. In part "a" we built the framework for our website for mthe first lab. We use javascript to add funciton to our actions on the site. We built it to take tasks as input and add them to the site cache. And remove it when the user clicks the trashcan icon. In part "b" we focused mainly on the server side of our website. We created a DNS entry for the server and enabled HTTPS for extra security.

## Design Overview:
The program starts with the dates. It looks at the dates of each task and updates them. Everytime a new task is added it will also update its date. The rest of the program goes over how it will update new tasks into the sites cache/storage. We have a few fucntions that add, update, read, and delete tasks fro mthe storage. Refreshing the page does not change them so it will stick with the user. In the second part of the lab I made the site more secure by adding HTTPS certificate and other DNS.

![Screenshot](./img/diagram.jpeg)
![Screenshot](./img/website_screenshot.png)
![Screenshot](./img/java_script_1.png)

## Questions:
- What are two differences and similarities between JavaScript and a previous language you have used (e.g. C++ or Python)? (Think of differences and similarities that are more unique to these 2 languages, not all languages in general.)  
The only other language I reallly programmed with was python recently. The biggest differneces I noticed were the fact that javascript seemed alot more simple. It used lots of varible type things. I also noticed that it was very similir to actual java. It used brackets and semi-colons when programming.

- What is the difference between JSON and JavaScript objects?  
JSON is more like a text and JavaScript is the program that actual runs and changes your website.  

- If you open your web page in two different browsers, will changes on one appear on the other? Why or why not?  
Yes it will, when I was running the server in AWS. The changes would happen anywhere as long as I uploaded it to the server. If not,and I ran it locally, I would only see the changes on one browser.

- How long did you spend on this lab?  
  I probably spent around 5 hours on this lab.

- What is the difference between http and https?  
Http is less secure than https. Https requires a certificate to say that your site is officially secure.

- What does the A record do in your DNS domain?  
An A record is a type of DNS to help secure your website. It points you in the right direction and ip address to get to your website.

- Which key does the `certbot` tool send to Let's Encrypt to be embedded in the certificate; the public key or the private key?  
It allows us to encrypt a public key but keep our own private key on our computer.

- What is the TTL setting in DNS, what are the units, and what does it do?  
TTL is a setting that tells the DNS how long they should cache bfore asking the DNS server again. The units are the seconds

- The DNS registrar tool is new this year. What did you like about it? What could we do to improve it? (Any answer gets full credit.)  
I really liked the tool it helped the assignment go alot more smoother and simpler.

- How would you incorporate bash scripts in your future? 
I would use them more often to setup servers and to run automated portions of my code.

## Lessons Learned:
The biggest lesson I learned was how much java script can manipulate our website. With the code that I went through and wrote I was able to but the muscle behind my website. One of the first things I learned was how to format the date in a fucntion. With the different symbols that javascript uses it was cofnusign at first but I was able to get a hand of it. Another thing I learned was how to read the tasks into the storage. With a read storage function it allowed us to input a task into the website chache. The last big lesson was removing and updating the tasks. Very similar to creating one We would update the sites storage with a function and it wouldn't reset even on a refresh. We have to remove it on the site before the storage will empty.

## Skills Acquired:
- Javascript programming
- Knowledge on website storage/cache
- How to create/update and remove parts of the storage.
- Give fucntion to a website.

## References:
lucid.app  
dns.itc210.net  
tuxpenguin.itc210.net  
academy.instructure.com


