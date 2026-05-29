### The Brief:
You have been tasked by a client whose network was compromised and brought offline to investigate the incident and determine the attacker's identity.

Incident responders and digital forensic investigators are currently on the scene and have conducted a preliminary investigation. Their findings show that the attack originated from a single user account, probably, an insider. Investigate the incident, find the insider, and uncover the attack actions.

### Q1:
File -> Github.txt: What API key did the insider add to his GitHub repositories?

The file Github.txt contained the URL for the insider's GitHub account https://github.com/EMarseille99. Once I was on their account, I went to their Contribution Activity and looked for anything of note. This was easy as there was only 3 days of activity with them cloning 13 repos on 2020-05-19, creating a repo (Custom-Login-Page) on the 23rd and making 4 changes to this repo the next day. With this info, there was only one repo they had edited so this is the one that would have any relevant information and the others were only there to fill up their repository list. In this repo, there was only relevant file which was Login Page.js. At the top of this file was their API key
#### aJFRaLHjMXvYZgLPwiJkroYLGRkNBW

### Q2:
File -> Github.txt: What plaintext password did the insider add to his GitHub repositories?

Scrolling down the Login Page.js file, there were 2 lines as follows

    Password: UGljYXNzb0JhZ3VldHRlOTk=
    Password(base64)

Using a Base64 to plaintext tool, the password was revealed as 
#### PicassoBaguette99

### Q3:
File -> Github.txt: What cryptocurrency mining tool did the insider use?


Looking at the repositories they had cloned earlier, we could see there was only one Crypto mining tool among these, which was
#### xmrig

### Q4 & Q5:
On which gaming website did the insider have an account?
What is the link to the insider Instagram profile?

These could be found in a couple ways, however I found this by using the tool https://whatsmyname.app
by searching EMarseille99 it revealed they had a Steam account, as well as providing me with their Instagram account.

Alternatively, Steam could be revealed by finding their Instagram account and seeing the QR code they had posted referencing Steam.
#### Steam
#### https://www.Instagram.com/emarseille99/

### Q6:
Which country did the insider visit on her holiday?

On Instagram, she posted a picture with the caption "Once in a lifetime holiday here, love me some slings x". Reverse image searching this reveals it as the Marina Bay Sands Hotel in 
#### Singapore

### Q7:
Which city does the insider family live in?

Also on their Instagram, 2 posts with the captions "Nice to meet friends & family Photo 1/2" & "photo 2/2" have images which reveal the area as 
#### Dubai

### Q8:
File -> office.jpg: You have been provided with a picture of the building in which the company has an office. Which city is the company located in?

Very simple question, reverse image search or looking for the locations listed on the signs reveals the city as
#### Birmingham

### Q9:
File -> Webcam.png: With the intel, you have provided, our ground surveillance unit is now overlooking the person of interest suspected address. They saw them leaving their apartment and followed them to the airport. Their plane took off and landed in another country. Our intelligence team spotted the target with this IP camera. Which state is this camera in?

Another case of reverse image searching, this reveals the state they were spotted in was 
#### Indiana

### Overview
Overall, this was a pretty fun but simple lab with heavy focus on locating places based on discovered images