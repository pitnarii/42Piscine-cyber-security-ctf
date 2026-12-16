# Fizzbuzz
# Introduction

Web security isn’t just about protecting information; it’s about understanding how
users interact with a page, how data is processed, and what vulnerabilities might arise.
Learning to identify and exploit errors in web applications will allow you to see the digital
world from a new perspective, preparing you to design safer and more resilient systems.
In many web applications, not all routes have a visible link or button exposing them.
Some systems, such as content management platforms, include specific routes for administration or debugging that can only be accessed by knowing their exact address. This
exercise will teach you how to perform brute force enumeration to find these routes and
assess their security.
What you’ll learn in this exercise:
• Techniques for enumerating routes in web applications.
• Using tools to detect undocumented routes.
• Identifying insecure configurations in content management systems.


## description

Here is the URL of the website you are going to exploit:
http://cybersec.42bangkok.com:3318.
This website has a hidden directory, are you be able to find it?
• Have you found the flag.txt file?


## how the exercise was solved

In this exercise I have used wfuzz to enumerate a hidden directory on the webpage.

command: 
wfuzz -c -w /usr/share/wordlists/dirb/common.txt --hc 404p:// httcybersec.42bangkok.com:3318/.com

Unfortunately, I cannot include the screenshot, as the website is only accessible while on-site at 42 Bangkok.

The command showed me the hidden directory called 'admin', which I can click to the admin directory where the flag.txt will be located. 

http://cybersec.42bangkok.com:3318/admin
