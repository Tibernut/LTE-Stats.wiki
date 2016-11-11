Welcome to the LTE-Stats wiki!  
How to use:  
First, sftp to your SAM server and navigate to /opt/5620sam/lte/stats  
Here you will see many folders named YYYYMMDD.  
Copy some of these folders someplace convenient.  
On the first line of path.txt type the full path to the folder containing the stats  
On the second line of path.txt type the full path to a temporary folder.  
**Caution**  All files in this folder will be deleted by the program so be safe.  

The GUI is pretty self explanatory:  
![](http://i.imgur.com/hj6aB2k.png)

Select the start/stop date and time, the site, and the counter then click Accept.  The resulting graph will display.  
![](http://i.imgur.com/ZmPB7T0.png)

Problems:  
Occasionally for counters with multiple value sources (IE counters for individual cells) the data values get swapped.  I need to find a more reliable way to parse the XML.  