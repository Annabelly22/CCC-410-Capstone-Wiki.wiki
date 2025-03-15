# Running and Testing API Defender
Started server in Vscode terminal:<br>
![image](https://github.com/user-attachments/assets/0911656f-31e5-468d-8097-28d4747f0977)

## Sending a POST request using POSTMAN:
![image](https://github.com/user-attachments/assets/d50cc755-1c48-4365-84c6-27803120e244)

# Security Implementation
Tools in Use:
* API Deployment to the Cloud: The API is being moved to the cloud for better scalability and access control.
* Database: MongoDB is being used as the database, offering high performance and flexibility.
* Postman: Used for testing API endpoints and ensuring correct implementation of security features.
* Git: Version control system for tracking changes and collaborating on the project.<br>

![image](https://github.com/user-attachments/assets/f406a373-c58e-418f-989e-96e28320ef92)

## API Testing Using curl Command
To test the API, the following curl command was used to verify that the API is running correctly and to check its content:

> $headers = @{
>     "Content-Type" = "application/json"<br>
> }<br>
> PS C:\Users\anabe\OneDrive\Desktop\api-security-tool> Invoke-WebRequest -Uri "http://localhost:5000/scan" -Method Post -Headers $headers -Body <br>
>'{"api_url": "https://example.com"}'<br>
<br>

This command sends a POST request to the local server at http://localhost:5000/scan with the specified JSON payload ({"api_url": "https://example.com"}). The headers indicate the content type as JSON to ensure proper parsing.

## React Installation for GUI
![image](https://github.com/user-attachments/assets/b2ca3e44-1f39-4758-bc30-d51c1e8036ce)

