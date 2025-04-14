# Functionality
## Database
The database (Mongodb)has been linked to the API to allow it better recognize functional API. The phase was used to increase the functionality of the database to allow for more complex features later on if necessary as well as increase the functionality of the tool.

![image](https://github.com/user-attachments/assets/e8e0c1ab-b815-4f21-a914-f5826345375c)

## GUI and Domain Setup
The domain has been setup using Hostinger under the address api-defender.com. Troubleshooting to ensure smooth deployment and speed is still underway. 

![image](https://github.com/user-attachments/assets/32924190-9c39-4cc2-a952-09fe0dd85a82)

For now the goal is to use a VPS from Digital Ocean to eliminate lag and ensure maximum up time. 


## Backend connectivity with VPS

server {
    server_name api.api-defender.com;

    location / {
        proxy_pass http://localhost:4020;

        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        client_max_body_size 100M;
    }
}


## Frontend connection between the frontend and the domain


server {
    root /var/www/capstone-webapp/dist;

    server_name api-defender.com;
    index index.html index.htm;
    location / {
          root /var/www/capstone-webapp/dist;
        try_files $uri /index.html;
    }
}

## VPS setup
* Pull the git to get capstone server and frontend
* Connect nginx to the VPS to deploy the domain/website<br>


![image](https://github.com/user-attachments/assets/212d5421-26b1-4abd-9e40-ffa62f9bd388)

* Domain and subdomain has been connected to the VPS. 
* Https has been activated for the account
* Certbot has been used to request a certificate for the website and secure the website. <br>

![image](https://github.com/user-attachments/assets/abe09066-4989-4893-9223-86ae82caa86b)

## Next Steps
* Carry out tests on APIs more extensively.<br>
* Tweak GUI 