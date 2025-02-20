# Running and Testing API Defender
Started server in Vscode terminal:<br>
![image](https://github.com/user-attachments/assets/0911656f-31e5-468d-8097-28d4747f0977)

## Sending a POST request using POSTMAN:
![image](https://github.com/user-attachments/assets/d50cc755-1c48-4365-84c6-27803120e244)

# Security Implementation
Current level of security installation that has been implemented. Tools in use to move API to cloud as well as database in use (MongoDB), Postman and Git<br>
curl command was used to test the API as well as check its content and whether it was running correctly:


> $headers = @{
>     "Content-Type" = "application/json"<br>
> }<br>
> PS C:\Users\anabe\OneDrive\Desktop\api-security-tool> Invoke-WebRequest -Uri "http://localhost:5000/scan" -Method Post -Headers $headers -Body <br>
>'{"api_url": "https://example.com"}'<br>
<br>

![image](https://github.com/user-attachments/assets/f406a373-c58e-418f-989e-96e28320ef92)
