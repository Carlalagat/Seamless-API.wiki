# TODAYS WORK

1. **Routes**  
   - Ensure all routes are working.  
   - CRUD operations for all routes and tables should function seamlessly.  

2. **Tailor Product Upload**  
   - A tailor should be able to post a new product.  
   - The product should be saved to the database.  
   - Images and videos should be uploaded to Cloudinary.  
   - Cloudinary should return resource links, which must be saved in the respective tables while maintaining relationships.  

3. **Forgot Password Route**  
   - When a user forgets their password, a reset password link should be sent to their email.  
   - Currently, tokens are generated but only logged to the console.  
   - Implement functionality to use these tokens with Nodemailer (and Gmail) to send the reset password link via email.  
   - When the user clicks the link in the email, they should be redirected to the reset password page.  
   - Since the frontend is not ready, all functionality will be tested using Postman.  

4. **Axios Requests in the Frontend**  
   - Handle API requests efficiently using Axios in the frontend.  
   - Ensure proper error handling and response management.  
   - Implement token-based authentication if required.  

5. **Guidance Needed**  
   - Assistance in implementing reset email functionality.  
   - Guidance on uploading media files to Cloudinary.  
   - Best practices for handling Axios requests in the frontend.  
