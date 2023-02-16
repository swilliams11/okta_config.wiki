# Okta Developer Setup
This Wiki describes how to setup and configure the Okta developer instance and generate sample JWTs.

## Register
1. https://developer.okta.com/signup/
This will allow you to generate your own Okta developer instance that looks like this. 
`YOUR_CUSTOM_ID.oktapreview.com`
2. Next, you login to your Okta instance using the username and password that you created when you registered.

## Configure Okta
1. On the left of the screen click applications. 
![image](https://user-images.githubusercontent.com/5075006/219454005-7e0d0218-6b64-4db4-9585-02e8bb300b80.png)

2. Click Create App Integration
![image](https://user-images.githubusercontent.com/5075006/219459180-d7017902-278c-45a9-a28f-40b9d1569cf8.png)

3. Select OIDC then select Web.
![image](https://user-images.githubusercontent.com/5075006/219460415-cce57fdf-1bf9-4f30-9b44-88a82fb9a69b.png)

4. Select the options as shown below. You will need to come back to this application and edit it with URIs from Apigee.
![image](https://user-images.githubusercontent.com/5075006/219469663-9b4a58cc-4a03-4c26-aac8-9b435a09cf0a.png)



