<div align="center">

# 🕵️ OhSINT

*One photo, one username, and a whole lot of oversharing. Turning a single JPEG into a full profile of a stranger.*

![Platform](https://img.shields.io/badge/Platform-TryHackMe-212C42?style=for-the-badge&logo=tryhackme&logoColor=white)
![Category](https://img.shields.io/badge/Category-OSINT-blue?style=for-the-badge)
![Difficulty](https://img.shields.io/badge/Difficulty-Easy-brightgreen?style=for-the-badge)
![Flag](https://img.shields.io/badge/Answers-7%2F7-success?style=for-the-badge)

</div>

---

## 🧩 So what's this room about

OhSINT is a pure **Open Source Intelligence** room. There's no machine to attack and nothing to exploit. You're handed one image (`WindowsXP.jpg`) and a list of questions about the person behind it: what their avatar is, where they live, which Wi-Fi they connected to, their email, where they went on holiday, and even their password.

Every answer is already sitting on the public internet. The room shows how small pieces of information (a copyright tag, a reused username, a tweet, a README, a hidden line of text) add up to a complete picture of someone.

---

## 🛠️ What I used

- **ExifTool**: reading the image's metadata
- **Sherlock**: hunting the username across social platforms
- **X (Twitter)**: the user's profile and tweets
- **WiGLE.net**: looking up a Wi-Fi access point by BSSID
- **GitHub**: the user's public repo and README
- **WordPress**: the user's blog
- **Browser "View Source"** (`Ctrl + U`): spotting hidden text
- **Kali Linux**: my attack box

---

## 🔍 How it went down

### 1. Pull the metadata out of the image

The only thing given is the photo, so I started with its metadata:

```bash
exiftool WindowsXP_1551719014755.jpg
```

Two fields stood out: **Copyright: `OWoodflint`**, which looks like a username, and a **GPS position** (`54° 17' 41.27" N, 2° 15' 1.33" W`).

![ExifTool output](images/01-exiftool.png)

### 2. Search for the username

A copyright name like `OWoodflint` is a good lead, so I ran it through Sherlock to see where it's registered:

```bash
sherlock OWoodflint
```

It returned a long list of platforms. Plenty of these are false positives, so I focused on the ones that fit the room: X (Twitter), GitHub and WordPress.

![Sherlock results](images/02-sherlock.png)

### 3. The Twitter/X profile: the avatar

On `x.com/OWoodflint` the profile picture is a **cat**, which answers the first question.

![Twitter profile](images/03-twitter-profile.png)

### 4. The tweet: a BSSID

One of his two tweets says he gets free Wi-Fi from his house and helpfully posts the access point's **BSSID: `B4:5D:50:AA:86:41`**.

![Tweet with the BSSID](images/04-tweet-bssid.png)

### 5. WiGLE: from BSSID to SSID

A BSSID is just the MAC address of an access point. [WiGLE](https://wigle.net) is a crowd-sourced database of Wi-Fi networks, so I searched the BSSID there (the *Network Search → BSSID/MAC* field). The single result gives the network name (**SSID**) as **`UnileverWiFi`**, with an estimated location of `51.5083, -0.1320`, which is in central London.

![WiGLE search for the BSSID](images/05-wigle-search.png)

### 6. GitHub: city and email

The `people_finder` repo on his GitHub profile has a README that says he's **from London**, gives his email **`OWoodflint@gmail.com`**, and links to his WordPress blog. So the email was found on **GitHub**.

![GitHub README](images/06-github.png)

### 7. WordPress: the holiday

The blog (`oliverwoodflint.wordpress.com`) has a single post saying he's in **New York** right now, which answers the holiday question.

![WordPress blog](images/07-wordpress.png)

### 8. View the page source: the password

The post looked a bit empty, so I opened the page source (`Ctrl + U`). Between the visible text and the footer there's a paragraph styled with `color:#ffffff`, which is white text on a white background, hiding the password: **`pennYDr0pper.!`**

![Hidden text in the page source](images/08-page-source.png)

---

## 🏁 About the flag(s) & answers

OhSINT has no flag file, just seven questions. Here are all of them with my answers (all accepted as correct by TryHackMe):

| # | Question | Answer |
|---|----------|--------|
| 1 | What is this user's avatar of? | `cat` |
| 2 | What city is this person in? | `London` |
| 3 | What is the SSID of the WAP he connected to? | `UnileverWiFi` |
| 4 | What is his personal email address? | `OWoodflint@gmail.com` |
| 5 | What site did you find his email address on? | `Github` |
| 6 | Where has he gone on holiday? | `New York` |
| 7 | What is the person's password? | `pennYDr0pper.!` |

All of this is fictional data made for the room, so there's nothing sensitive in sharing it.

![Answers accepted on TryHackMe](images/09-answers.png)

---

## 💡 What I actually learned

- **Metadata talks.** Photos can carry a name, copyright, device info and GPS coordinates. Strip EXIF data before posting anything.
- **GPS metadata isn't always home.** The coordinates in the photo point to northern England, but the person lives in London. Always cross-check one source against another before drawing conclusions.
- **Reused usernames are a trail.** One handle linked his photo, Twitter, GitHub and blog together.
- **Tiny details add up.** A BSSID in a tweet gave away a Wi-Fi network name and a rough location through WiGLE. A holiday post says when the house is probably empty.
- **Hidden isn't secret.** White text on a white background shows up instantly in View Source. Never store credentials in page content.
- **Defender takeaway:** the less you post, the less there is to correlate. Use different usernames per platform, keep emails out of public READMEs and check your own digital footprint.

---

<div align="center">

**Writeup by Simranjit Kaur** 🔐

[← Back to all writeups](../README.md)

</div>
