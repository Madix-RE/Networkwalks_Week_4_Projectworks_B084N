# Networkwalks_Week_4_Projectworks_B084N
This repo contains contents for week 4 for networkwalks. Specifically a detailed report and some screenshots taking during this project.

## Here Is A Brief Explanation On The Project
So, this weeks goal was to act as a pentester and test a website for any vulnerability. The website used in this case was medirozahospital.com. 
The first thing that was done was to perform some reconnaissance and upon looking into it something was observed and noticed. So it was seen that on the "paitent/login.php" page the username can be verified without the password. To be more specific this part of the website is able to let someone know if a user has an account. In this particular case it was confirmed that there is a user with the username "admin". Since I knew the user name but not the password, what I did was to attempt using brute force to break into the website using Burp suite. and after some time I was able to get the password.

After successfully logging in I was able to download 3 pdfs which were available in the admin page. Then i attempted cracking the pdf  by getting the hash values of the pdf using "pdf2ohn" and initially using John the ripper to do the actual cracking but, it was unsuccessful. Then I used the Networkwalks tools and I was able to get the password.Then I was able to open all the 3 pdfs.

Then I decided to look into the metadata to see if i could find something useful. The first 2 pdfs seemed normal but the 3rd one had some information on comments and in the end I was able to find the staff and shareholders of mediroza hospital through a hidden directory in the website. 
And that is basically what I worked on. It took a while but I was able to do it. There are more details in the pdf but this is basically a summary of what I did.

### THANK YOU FOR READING
