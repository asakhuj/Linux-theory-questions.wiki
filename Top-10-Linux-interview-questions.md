1. How can you see which Kernel version your system is running. <br>
Answer :  All details : `uname -a`
          Kernal version : `uname -v`
          Release details : `uname -r`

<br>
2. Command to check the details of a particular interface. <br>
    `ip addr show <interface name>`    


<br> 3. How to check free disk space <br>
Answer : `df -ah` <br> where ah stands for human readable formatting

<br> 4. How to check the status of a service. <br>
     Answer : there are two ways: `service <service_name> status` and `systemctl status <service_name>`

<br> 5. How would you check the size of the directory contents' <br>
     Answer : `du -sh <directory_path>`

<br> 6. How to check the open ports in Linux <br>
    Answer : `netstat` But this command gives a lot of output. Better way is to use `netstat -tulpn`, tulpn stands for TCP, UDP , Listening Port Number.
    
<br> 7. How to check CPU usage for a particular process. <br>
     Answer : `ps aux | grep <process_name>` and `top`
