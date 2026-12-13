# index.html
# Introduction

Web security isn’t just about protecting information; it’s about understanding how
users interact with a page, how data is processed, and what vulnerabilities might arise.
Learning to identify and exploit errors in web applications will allow you to see the digital
world from a new perspective, preparing you to design safer and more resilient systems.
This exercise is a warm-up to introduce you to web penetration testing; you will learn
to look beyond the surface to uncover hidden elements and understand how they could
be exploited in an attack.
What you’ll learn in this exercise:
• Methods for finding hidden files and functionalities.
• How to identify undocumented elements in web applications.
• Analysis of the potential implications of forgotten data.

## description

Here is the URL of the website you are going to exploit:
http://cybersec.[campus].[tld.]:3317.
This website has a vulnerability, and if you manage to exploit it, you will obtain the file
flag.txt! Good luck ;)

*The use of automated tool is prohibited in this project. 

## the exercise was solved

The goal of this exercise is to find a hidden directory listing on the target website:
http://cybersec.42bangkok.com:3317

![alt text](image.png)

Clicking the hint redirects to another page where the message tells you to check the HTTP URL:

http://cybersec.42bangkok.com:3317/contents/hint.html

Examining the URL shows that `hint.html` is located inside the `contents` folder, which suggests that directory listing may be enabled for that path:

http://cybersec.42bangkok.com:3317/contents/

Navigating to this URL reveals the directory listing. Unfortunately, I cannot include all the screenshots, as the website is only accessible while on-site at 42 Bangkok.