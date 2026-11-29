I already started journalling when building this project for pixl, so I figured I'd bring this here to justify my hours anyways. 


# 12 September 2026
_Starts ancient Kung-Fu Panda music_

With a new day, comes a new quest--AND TODAY WE'RE BUILDING THEEEEEEE
PIXL BUILDER PAGE

Did y'all miss me (I say to a literally non-existent audience while the reviewer looks like ts
https://cdn.hackclub.com/01a096d3-102b-7840-a555-0ccfd54fe699/journal-1789236809140.png

Anyhow, today is Pixl Trial Day! Here's what I got done during the first 2.6 hours of this project:

## The toggle System
My website compromises of 2 states: Regular and Pixl. When the toggle is off, it shows my normal portfolio--contrarily, when on it shows a Pixl version, aka the main builder page. I'll admit, Im spending ~1 hour on the toggle, because it's taking a few iterations for my inexpertise touch to work :3d-sad-emoji:
https://cdn.hackclub.com/01a096d7-5381-7079-b2b6-89de7536f58f/journal-1789237088561.png
https://cdn.hackclub.com/01a096d7-13c5-77b1-9fbd-7e86f5ec8b8e/journal-1789237072330.png



I initially used the .active toggle for the class in order to change the state of the toggle, but in the end, I migrated it all to a new stylesheet that is toggled on and off in the Event Listener for the toggle in JS.

I also created the main window logic using a boolean system. Toggle on, windows change, toggle off window back. That took like ~10 minutes to implement.

Marquee Text
This was as new as the toggle-but not as fun imo lol. It's just css, main outer wrapper, inner and 2 duplicate texts being translated for a smooth animation.

The main culprit taking so much time was the responsive design: the img in the toggle for the Pixl Logo took me SO LONG to adjust in ratio according to the width/size of toggle border but I got it in the end. Crazy work.

It sounds little when I say it like this, but the number of iterations I needed to do in order to get to this stage was crazy, especially with the toggle logic: and II haven't figured out its animation yet.

See you in the next one;

Love,
Meeran



# 13 September 2026
*AHHHHHH I DID ITTTTTT*
*I SAVED THE WORLD FROM GLOBAL WARMING--I MEAN, I FINALLY GOT THE TOGGLE ANIMATION WORKINGGGGGGGGG*

_Ahem, with a new day, comes a new quest_---I'm getting tired of this shi

## Updates:
I ended up using two states, toggle-button.on, .toggle-button.off, which are in different stylesheets. When the toggle is pressed the two stylesheets alternate, and a new class is added to the element through JS. I had to give up on @keyframes, because I can't get it to work like the marquee. Cries in dumb.
I then positioned the toggle relative to the screen and adjusted it size.
Imported Pixl Cursors and added them to existing hovers. I had to edit their size to 32 from 52 since it wouldn't work
These were the main things I needed to set up for both of the sites.

Now I intend to make the first version: my normal portfolio first fully, then work on the Pixl one.


https://cdn.hackclub.com/01a09969-4599-7457-82bb-c0e606883b2e/journal-1789280207885.png
https://cdn.hackclub.com/01a09967-d34e-7b4f-9d1e-ab298aa60bc1/journal-1789280113119.png


Updates soon.

Love,
Meeran


# 13 September 2026
_Sighs in tired_
I don't know why it's taking this long to finish such little snippets of code. Everytime I try and add something, another malfunctions. It's taking frever to get the layout and spacing right.

*BUT MAMA AIN'T RAISE NO QUITTER*
A huge fight compromising of 50+ insertions and iterations later, profile container and maquee adjustment is done!
I was specifically fighting for my life because of the marquee not lining up relative to the profile pic size, but I got it sooner or later. I had to remake the HTML structure and go from there; it was fun at the end ig.

https://cdn.hackclub.com/01a09ad9-7f08-75a2-bc7d-769a1fbbc17b/journal-1789304339960.png

Update soon.

Love,
Meeran



# 20 November 2026 
As the saying goes, the people feel an urge to complete some projects just as the program's deadline becomes 13 hours.
So, I'm gonna have to start over, since I have no idea what shi I wrote before. It's completely messy and imo kinda unfixable rn, so I'm gonna speedrun this before Pixl comes to an end. Ready, set, go :yay:
_Btw, this is when Pixl was closing; I had a sudden urge to finish it on time, which I obv didn't_

https://cdn.hackclub.com/01a1f869-5fef-71bf-973a-d126f2f5116a/journal-1795169017261.png



# 20 November 2026
Page 1: Original Mode
Profile Div
-Profile Picture
-Profile text
-Made widths relative to parent, latter given 22% width of the screen.

Profile Description
-Title
-Blinking cursor
-UL list
-Customized the bullet point/marker
-Used spans where needed

ScrollBar
-Added a scrollbar design
-Has a hover style

With that, I finished the homepage!

https://cdn.hackclub.com/01a1f92c-fb69-7962-890d-35df29b1f07f/journal-1795181836426.png
https://cdn.hackclub.com/01a1f92d-2537-7eea-b53c-54f3816d1070/journal-1795181847228.png

Next up, the project section.
Love, Meeran


# 21 November 2026

## Project Section
HTML:
-Project Section Divs
-Project containers for individual entry
-Project section title
-Project subtitle for individual entry
-Project image
-Project Repo (Button)
-Project Demo (Button)
-Project Description
-Hours and languages used for the project
<hr> as a line breaker

CSS:
-Buttons: Hover, active and normal mode for the github and demo buttons
-Styled them containers to make them (sorta) responsive
-Styled the description and hours
-Styled the hr line break

Duplicated it twice, real nice, it was because I'm displaying two projects, don't send me to Fraud Squad ♫

Aaaaaaand, that's it for the project section! Next up, the YSWS section

https://cdn.hackclub.com/01a1f95d-19fb-7336-8195-80687d9c88eb/journal-1795184989895.png
https://cdn.hackclub.com/01a1f95d-32c0-74e0-ab74-d29d9f226590/journal-1795184996391.png

Love, 
Meeran



# *Till here, hackatime tracked 7.9 hours btw!*



## YSWS Section (Page 3)

-Changed the hr length under the last project to a wider one
-Added divs for page 3
-Page 3 title 
-YSWS containers, I swear this was so fun
-YSWS dates, what I bought, and hours logged
-Buttons for the YSWS websites
# 22 November 2026
-It was really easy to get the containers altered for each YSWS, since they followed the same pattern hehe
-hr tag at the end 
![image](https://cdn.hackclub.com/01a207b9-8a20-7625-9c46-3c6a33178b12/paste-1795425927274.png)

_*Hackatime so far: 8.9 hours*_

Next up...Page 4: Upcoming projects! Hell yeah

Love, 
Meeran


# 23 November 2026
## Upcoming Projects Section (Page 4)

This will be fun, I said. It's easy, I said. We'll just reuse the styling and HTML structure from the project divs, I said.
DAMMIT
I thought, changing the profile divs to be after the project description would switch the profile box to the right, and problem wouldv'e been solved. Unfortunately for me, this was in fact, not the case. I had to tweak the already existing code for the project section, so it worked both for the current projects and previous project sections. Why didn't I make the design responsive from the start: A question I ask myself every single time. Anyways, here's the summary.
-Re-using the divs and HTML from the Past project section (Page 2) for the current projects one (Page 4), iterating the required parts
-Added styling using the style tag on Current Project Elements only
-Re-iterated existing Previous Project Styling so it can be used for both sections. The previous version used unconstrained flex items with no set widths, making the profile div change widths based on the width of the text description. So I added a locked profile div width, and made the text area flexible in width instead; the latter therefore filling up whatever space left over. Hell yeah.
-Locked the buttons and changed the cursor to not-allowed for the first 2 projects since they haven't been started yet.
-Left Meeran's YSWS github open and changed its links since I'm currently working on it, the website's still disabled though, I haven't hosted it yet.
-Added some hr tags under each project container and at the end

![image](https://cdn.hackclub.com/01a207ce-e0b3-70c1-b71d-b982900dbdb4/paste-1795427325592.png)
![image](https://cdn.hackclub.com/01a207cf-172a-7772-9f58-8a9468e6ff25/paste-1795427341520.png)

That's it! Current Project section's done! Just one more left for the normal mode, then I can get started on the pixl version, hehehehe

Love,
Meeran



# 24 November 2026
## Contact Me Section (Page 5)

Finally, the last section muehehehe
Here's what I got done 
1. 2 divs for the side by side contact form and links
2. Applied styling 
3. Section Title
4. Set up the form using formspree.io, it was super easy!
5. Created 3 inputs, name, title and message
6. Started styling, and gave up for the day hehe


# 25 November 2026
## Contact Me Section Part 2
1. Created the second side of the contact div
2. Added the icon, text, button and counter for thanks sent so far
3. Using flex to distribute widths
4. Changed the long message input bar to a textarea
5. Styled the input bars
6. Styled the contact form outline (took a while man)
7. Added some placeholders to textarea
8. Used the pre-existing button styles for the thank rory buttona
9. Created another button class for the send button in the form

That's side 1 of contact section done!
![image](https://cdn.hackclub.com/01a2119a-0934-79a4-a7c3-80a7ed7c4c8b/paste-1795591635212.png)


# 25 November 2026
## Contact Section Part 3

Damn.
Anyhow, here's the last part of what I did for the Original version
1. Style the right hand side of the contact page, with a message that apppears once the letter is sent.
2. Make some adjustments to the the action="" on the contact page. Initially, the user was redirected to a formspree page where the letter's sending success would be shown, but I adjusted it through JavaScript by cancelling the redirection and making sure the letter returns a success meessage before the display styling on the container shows up: hence making sure the right hand side of the contact page only appears after a letter's sent in (successfully).
3. Which brings me to the third thing: adding a counter. The letter on the website is managed by Rory, an Owl (Harry potter fan, anyone?). I have a Thank Rory button there, so I made sure to increment a set counter once it's pressed using JS. 
4. I wanted to make the thanks counter non-volatile, as in it won't dissapear after a reload, so I used localStorage to make it so.
5. I also forgot the text introducing Rory at the beginning, so I added it at the bottom; along with moving the button out of the letter outline (form element). Cool stuff, I really learnt a lot.


![](https://cdn.hackclub.com/01a216aa-b6c1-7882-84c5-f8cf1181750e/paste-1795676613260.png)
![image](https://cdn.hackclub.com/01a216ab-822b-7569-b117-17a16729daae/paste-1795676667321.png)

And that's it! 
Next up, the Pixl Version. 


# 26 November 2026
## Pixl Version: Page 1 About Me

*-HTML:*
1. Header
2. Div inside header for the text box
3. Text inside header..div..box YOU GET IT

I planned to use the previous HTML structure from the original verison, but honestly, it seemed a little too much work to change it one by one; so I deleted the copies.

*-CSS:*
1. Initial setup: body background color, font imports, and such
2. Styling the header, making it full width and centering its content. I also made sure to make it none-clickable (pointer-events: none), so it didn't interfere with the toggle. Also added a border bottom, so it looks like an <hr> tag
3. Header DIV, which contains that header text, was set to a percentage width, since it was otherwise interfering with the toggle button on the left.

That's it for today. 
![image](https://cdn.hackclub.com/01a21d93-0b6e-7e14-9cf6-1755a92c2c0d/paste-1795792503593.png)

I'll try to get more done in the next one.

Love,
Meeran


# 28 November 2026
## Pixl Version: Page 1 About Me

And there goes my five day streak :cryin: 
Anyhow, the early bird catches the worm, and it's 7:45AM so, nomnom

1. Toggle Button: I accidentally added a 2vh padding-top to the body in base.css, which was causing misalignments with my header. I removed that, and made the toggle's position abosolute with a higher index so it doesn't interfere with the header.

*-HTML:*
1. A new div for the about me page
2. Profile div for the entire profile section (profile pic + text description)
3. Profile img div for the image and date joined
4. <ul> for the text description
5. <p> and <span> for the text title
6. <p> for the date joined

*-CSS:*
1. Styling the profile div to flex so I can align the profile img and text side by side
2. Add a little padding and margin so the exterior's well aligned 
3. Profile Img Div: Make its children centered and style the exterior with the pixl box shape
4. Making the profile div and text description shares of the total width using flex: 1 (or 3) so it stays as responsive as I can make it
5. Making the profile image centered
6. Styling the profile img div so that its aspect ratio and max widths are kind of responsive
7. Styling the titles, and highlighting the neccessary parts with <span> 
8. Styling the <ul> and the bottom text under the profile pic
9. Styling the <hr> tag at the bottom

That's about it! Next Section's up: My Crew (ahh this is kinda making me cringe)
![image](https://cdn.hackclub.com/01a22076-cda9-70de-9c0f-71e99a35f290/paste-1795840985757.png)


Love,
Meeran

# 28 November 2026
## Pixl Version: Page 2 My Crew
*HTML:*
1. Crew section div
2. Crew member div
3. Crew profile picture
4. Crew text div
5. Crew name <p>
6. Crew descriptions (2 <p>)
7. Oh, and the section's title of course! You'll see it at the top, "My crew" in a box design

*CSS:*
Phew I did a lot
1. Changing the cursors to custom ones! Like the ones on the Pixl Website. It was changed for the toggle button (I had to remove the original hover in base.css for it), profile pictures, and essentially anything with that distinct box design around it with a box shadow
2. Styling the profile divs, mainly styling the img so it has the design I mentioned earlier with box shadow and a transform when it's hovered
3. Crew member name
4. Crew member descriptions
5. The section title
Man..I thought I did more.

After making a single one, it was easy work since I just had to swap the names! Man do I love reusable code.
Then, I reused the <hr> tag I styled from before (I edited it's top margin so it's more suitable to be reused), and voila! I finished up the crew section just like that. 
I also imported the pixelated profiles of the orgs and reviewers!

See how important it is to check the journals so I don't get flagged for copy pasting my OWN code? Good on you for checking :)

![image](https://cdn.hackclub.com/01a22272-223c-7292-93fe-8a9c7120ffe9/paste-1795874232165.png)
![image](https://cdn.hackclub.com/01a22272-3dc3-7f92-a63c-13f22314c4bc/paste-1795874241399.png)

That's it for this session. Next up's the Contribution section

Love, 
Meeran


# 28 November 2026
## Pixl Version: Page 3 Contributions to the Core

*HTML:*
1. Section title, like usual
2. Section div, like usual
3. Contribution div
4. Contribution Project Logo
5. Contribution Project Name
6. Contributions Project Description
7. Contribution Project Stat gains--man, you know the drills
Anyhow,I also imported the icons for the RE, pixels and hours.
\
*CSS:*
1. I changed the bg color of the toggle exterior in the normal state of the portfolio since it was transparent before and kept overlapping with other elements because of its high x-index.
2. I reused the profile styling for the crew profile pic I made, since it's literally identical 
3. I styled the exterior div for the right-hand side details of the project, flex-direction row and all that
4. Styled the title and sub-title of the section
5. Styled the profile picture duh! Using the already existing styling ehe
6. Styled the project title, description, spans for highlights, and divs with flex direction set to row for the stats
7. I also added a little "disclaimer" for the second project since I technically never sent it to pixl. The rates are all real though. 
8. <hr> tag, as usual at the bottom


That's it! The last section's the contact page, can you believe we're almost done? I'm about to cry. 

![image](https://cdn.hackclub.com/01a222c1-a4a8-70c8-a1fe-7542cb6b1380/paste-1795879443224.png)

See you in the next one!

Love,
Meeran



# 29 November 2025
## Pixl Version: The Last Page (Contact Section)

Damn. This is it.
*HTML*
1. Contact section's titles and subtitle
2. Form with the custom action link  (I used the same one as in the original version)
3. Title Input Bar
4. Details TextArea
5. A tiny subtext <p> mentioning my posting times hehe
6. A live timer of my timezone
7. The thing that took the most time: Making that damn square li centered and pretty in the "Letters currently accepted" text
8. A hidden at first text for a success message when a letter is sent


*CSS:*:
1. Contact Form
2. Contact title and subtitle
3. The input bar and text are
4. The subtexts under the form
5. A hover, active and normal state of the submit button


*JS*:
1. I recopied the code I used for the first form initially, changing the IDs and the RoryDiv for my pixl success message div.
2. I made the live clock of my timezone using a function that updates every second (obv, it's a clock)


Aaand...that's it folks. We're done. There's definitely more responsive design implementations I could've done, but sigh. 

![image](https://cdn.hackclub.com/01a22857-3fd6-782c-9f60-847908794487/paste-1795973134149.png)

See you, in another project.
Love,
Meeran