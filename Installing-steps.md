# add some automatic steps
## add to crontab, follow these step :
add to crontab, follow these step :
1. save this file to .sh file extention
1. add chmod +X (execute) to this file
1. open crontab as specified with your operating system. 
   type on terminal : sudo crontab -e (on linux mint will open nano as editor)
1. set your crontab configuration
   then add time specific :
   as example, to run schedule execution 3 times daily please change minute and hour bellow,
> *    `5 1 * * * /home/harapaninsani/Khanza/Update/khanza-mysql-backup.sh`
> *    `5 9 * * * /home/harapaninsani/Khanza/Update/khanza-mysql-backup.sh`
> *    `5 17 * * * /home/harapaninsani/Khanza/Update/khanza-mysql-backup.sh`
1. save your crontab configuration by press ctrl + o then press enter. to exit pres ctrl + x 
1. done

## add to google drive / onedrive (cooming soon), follow these step :
1. create a google drive account
1. download insync from http://bit.ly/insync-cloud or alternate free https://liberodark.github.io/ODrive/
1. install to your gui os
1. change some configuration
1. done 
