# Solitaire

> Configured in nginx.conf:
```nginx
location /solitaire{
      alias /usr/share/nginx/solitaire_static;
      index index.html;
      try_files $uri $uri/ =404;
    }
```
> Static [files](https://github.com/DeadFoxx1/home-lab-ig/tree/main/solitaire_static) added to /solitaire_static

# About:
Use the existing nginx server to serve html [files](https://github.com/DeadFoxx1/home-lab-ig/tree/main/solitaire_static) for my solitaire game     

# Why tho?  
Well I made the thing and spent a considerable amount of time figuring out how to make it run (decently) on the web. Why not actually put it there?

# Sources:
The files were built using pygbag  
I technically didn't need "sources" for making nginx serve html (bc it's not hard to do lol) so I'll leave you with my [solitaire](https://github.com/DeadFoxx1/python_solitaire) repo instead :3

# Access:
Nginx is open on port 443 and solitaire can be accessed using https://hostname/solitaire  
(in my case it was https://raspi.local/solitaire because that's what my server's hostname was)    