# Why is this important?

Zap is useful as a tool for penetration testing and is useful for discovering security risks and vulnerabilities of the system and its data.

## What are the three common stages of the Penetration Testing process and what tasks are performed at each one?

Explore – The tester attempts to learn about the system being tested. This includes trying to determine what software is in use, what endpoints exist, what patches are installed, etc. It also includes searching the site for hidden content, known vulnerabilities, and other indications of weakness.

Attack – The tester attempts to exploit the known or suspected vulnerabilities to prove they exist.

Report – The tester reports back the results of their testing, including the vulnerabilities, how they exploited them and how difficult the exploits were, and the severity of the exploitation.

## Explain a “main-in-the-middle proxy” in non-technical terms.

A man in the middle proxy is basically, pretend you're sending a letter to someone, as it's being sent someone manages to intercept it and copy and take all the information done then send the letter off to the same person without raising suspicion and vice versa. 

## What are the 2 spiders available for use in ZAP?

1. Traditional Zap Spider

2. Zaps Ajax Spider

## What situations are they best suited for?

1. The traditional ZAP spider which discovers links by examining the HTML in responses from the web application. This spider is fast, but it is not always effective when exploring an AJAX web application that generates links using JavaScript.

2. For AJAX applications, ZAP’s AJAX spider is likely to be more effective. This spider explores the web application by invoking browsers which then follow the links that have been generated. The AJAX spider is slower than the traditional spider and requires additional configuration for use in a “headless” environment.

## Things I want to know more about:

I want to see the Spider's in action and how well they can be used for pen testing

## Resources: 

https://www.zaproxy.org/getting-started/