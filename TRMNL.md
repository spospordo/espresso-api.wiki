# What is TRMNL

I use a TRMNL eink display to display the website that this project generates.

https://usetrmnl.com/

# Why so complex

TRMNL takes a screenshot of the website by copying the website source and loading it on its own servers (as far as I can tell).  Therefore, you can not rely on it having connection to your servers to load content or values.  Also, any images need the full link location. 

# Updated Information Delay

Since TRMNL software limits updating website screenshots to hourly, that is the delay. However it depends when in that time period you submitted the changes to your espresso recipes. 

The server.js file usually processes within 30 seconds including completing the FTP or Git transfers. Git pages usually publishes the changes in 10 minutes or so, and I'm sure most hosting solutions would be similar.  Then based on its own timer, the TRMNL screen will call TRMNL platform for an update, and reaches out to your hosting site or github pages site to screenshot and display the website. 