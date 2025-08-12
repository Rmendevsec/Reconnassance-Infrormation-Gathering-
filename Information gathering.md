

## Topics

- What is information Gathering/Footprinting/
- Which information we gather
- Types of information gathering
- How we gather information
- Reverse image search
- Google hacking

## Information gathering /Recon/ Footprinting

- It is **collecting data about some network/host/system**
- Footprinting => Footstep + printing (looging)
- Most of the people find Footprinting boring, but it is a very important part of Ethical Hacking. Almost 85% of Hacking

## Why do we need Recon ?

- Imagine, We are going to rob a bank .. what do we do?
	- Know how much polices are there in the bank
	- Know the doors (way in and out)
	- Know if there is the CEO
	- Know which time is Good for robbery
- To Get access on system 1st we have to know the system.
- **Knowing the system** will lead we to know if the system is **vulnerable**

## Types of Information gathering

- **Based on how we do the recon**:
	1. ==Active Footprinting==
	2. ==Passive Footprinting==
## 1. ==Active Footprinting==

- This kind is when we try to gather information directly by contacting that person.
	- **Example**: When we go to the bank and ask for some information
	- Chatting with person on  social media to know about them.
- Doing ==Active Footprinting== without permissionis **ILLEGAL !!**

## 2. ==pASSIVE Footprinting==


- This type of information gathering is when we gather information from another person, 3rd party or by checking public sources.
	- **Example:** 
		- TO know the bank working time i can see the posted text.
		- TO know someone name by reading the username

## What type of information do we gather

- We gather information for different things 
	1. Host
		- Website
		- Computers
		- Smart Phone
	2. Network
		- Home Network
		- Company Network
	3. Person/Organization
	4. Application

## How do we gather information ?

### A. Websites

- The information we gather about a websites are
	- IP Address
	- Development frameworks
		- Technologies used and version
	- Name
	- DNS information
	- Subdomains, Assets, Contents


## To get IP

- To get IP address of some website
	- Active recon
		- ping <website_url_link>
		- nslookup <website_url_link>
		- host <website_url_link>
			- In those case we cant use http://www we simple type the website.com
```terminal
host google.com

nslookup facebook.com

 ping insa.gov.et
```

- Passive rcon
	-  www.nslookup.com

## To get Development frameworks

- Use simple browser extension
	- Wapplyzer
	- Builtwith
- Terminal tool
	- Whatweb

```terminal
sudo apt install whatweb
```

```terminal
whatweb insa.gov.et
```


## To get the name

- We can simply see the title of the websites or texts inside the page also the url

## Details about domains

- For this we can use whois terminal + website tool
	- sudo apt install whois
	- whois
	- dig
## B. Computer /Phone

- The information we gather about a Computers/Hosts are
	- IP Address
	- OS information
	- Host Name
	- MAC address
	- Open service or ports

## C. Networks

- The information we gather about networks are
	- IP Address
	- Architecture
	- Class and Type of Network
	- Subnets/ VHOSTs
	- Hosts on that Network
	- Strength and security

## D. Personal Information

- The information we gather about a persons are
	- Full Name
	- Address
		- Physical Address
		- All Social Media Address
		- Phone address
	- What the person loves
	- Job
	- Friends
	- Status
	- Skills

## OSINT (Open Source Intelligence)

- Gathering and analyzing different information based on public resource passively is called **OSINT (Open Source Intelligence)**
- We can get lot of informations for system, user, host,... through passive activity.
- There are many methods , Lets see about Personal information:...

## Getting Names by Phone number

- For this purpose we can use

	 https://www.truecaller.com

- We can get the phone number from social media like Telegram, some posted promotion, from website

## Getting Social Media Address

- If we have Full name of a person, Just use search engines (google, bing, yahoo)
- Also we can use tool called sherlock from github

```terminal
python3 sherlock.py fullName
```

```terminal 
python3 sherlock.py Abebe Kebede
```

## Getting Physical Address

- People share their living address on social medias info page.
- Else there are many mathods:
	- Sending links and when people access the link we can get the IP then we can just geolocate the place
## IP Geolocation

- If we got the private IP address of someone we can insert it to

	https://www.ipgeolocation.net

- The method of getting the IP might be tricky but detail we will learn on Social Engineering class


## Knowing People's behaviour and Obsession

- Peoples are being open on social medias, so we have access about person behaviors and likes.
	- **Example:** Instagram is the best place to get info about some user
- Also by seeing Telegram profiles we can get more information about their, religion status, mindset, ideology, family
- By checking their followings/friends we can get more common pictures and events, etc...
- THIS IS OSINT !!!

## E. Applications/Softwares

- The information we gather about a Application are
	- What are made up of
		- Which programming language used
		- Which framework used
	- Source code
	- Their logic and Function
## Reverse IMage Search

- It is a technique of searching with images.
- We all search text but we can search with images to This can give as more information
- **It is not 100% accurate**
- We can use:
	- https://tineye.com
	- https://www.labnol.org/reverse
	- https://images.google.com

## Google Dorking (Google Hacking)

- It's not hacking into Google servers!
- Google hacking is using different **Google Operators** to effectively optimize search result.
- It also involves using Google to **Identify vulnerabilities in websites.** 
- Results are **highly customizable.**
- **THIS IS THE MOST POWEFUL SKILL FOR HACKER!**


## Basic Operators


- **For inclusion of something common (+)**
	- Adwa Tech +ceo > don't add space between the sign and the word
- **Terms we want to exclude (-)**
	- Antivirus -software
	- Georgia -america -state
- **Search for an exact term ("")**
	- `"How to eat food"`
	- "Adwa Tech"
- **( * ) any word (wild card)**
	- It used when we don't know a word. Google files in the blank.
	- **Example:** Best * for students -> might show “best **laptops** for students”, “best **apps** for students”, etc.
- (|) **OR Operator - Boolean Search**
	- The pipe | means **OR**. use it to search for results that have **one term or another**
	- **Example:** Laptop | tablet -> shows results with **laptop** or **tablet** or both.
## Advanced Operators 

1. **intitle:**
	- Shows pages that have our word or phrase in the **title** 
	- **Example:** `intitle: "Hackers Bible"` -> finds pages with **Hackers Bible** in the title
2. **intitle:index.of**
	- Used to search for open file directories.
3. **inurl**:
	- Finds pages where the keyword is in the **URL**
	- **Example:** `inurl:view/index.shtml` -> looks for pages with that in the link
4. **filetype**:
	- Searches for specific **file types** like PDF, TXT, DOC, etc.
	- **Example:** 
		- `"Hacking" filetype:pdf` -> finds PDFs about hacking
		- `filetype:txt` -> finds .txt files.
5. **intext:** Shows pages that have the word or phrase in the **body text** of the page
	- **Examples:** ``intext:"Hackers in Ethiopia"`` -> finds pages with that phrase in the content

## Mixing Operators

- `inurl:securethiscompany.com intitle:index.of`
- `"mysql dump" inurl: filetype:sql intext:password`
- `inurl:ftp "password" filetype:xls`
- `intitle:admin intitle:login`

## GHD - Google Hacking Database

- It is a collection of **Google search queries** (called **Google dorks**) that can be used to find:
	- Sensitive files
	- Exposed login pages
	- Vulnerable servers
	- Misconfigures websites
**Link:** [https://www.exploit-db.com/google-hacking-database](https://www.exploit-db.com/google-hacking-database)