Flask Blog Website

A simple and dynamic blog website built using Python Flask, HTML, and Jinja2. This project allows users to browse blog posts, view individual articles, and send messages through a contact form.

🚀 Features
Home Page: Displays all available blog posts.
About Page: Provides information about the blog.
Contact Page: Allows visitors to send messages.
Individual Blog Posts: View detailed content for each blog post.
Contact Form Handling: Collects visitor details, including name, email, phone number, and message.
Dynamic Content Rendering: Uses Jinja2 templates to display blog posts dynamically.
External API Integration: Fetches blog post data from an npoint API.
🛠️ Technologies Used
Python
Flask
HTML5
CSS3
Jinja2
Requests Library
npoint API
📂 Project Structure
text
flask-blog-website/
│
├── app.py
│
├── templates/
│   ├── index.html
│   ├── about.html
│   ├── contact.html
│   └── post.html
│
├── static/
│   ├── css/
│   ├── images/
│   └── js/
│
└── README.md

⚙️ Installation and Setup
1. Clone the Repository
bash
git clone https://github.com/your-username/flask-blog-website.git

2. Navigate to the Project Directory
bash
cd flask-blog-website

3. Install Dependencies
bash
pip install flask requests

4. Run the Application
bash
python app.py

5. Open in Browser

Visit:

text
http://127.0.0.1:5000/

🌐 Available Routes
Route	Method	Description
/	GET	Displays all blog posts
/about	GET	Displays the About page
/contact	GET	Displays the Contact page
/form-entry	POST	Handles contact form submissions
/post/<index>	GET	Displays an individual blog post
📡 API Integration

The project uses the npoint API to retrieve blog post data in JSON format.

python
posts = requests.get(
    "https://api.npoint.io/c790b4d5cab58020d391"
).json()


You can replace this URL with your own npoint API endpoint to display your custom blog posts.

📬 Contact Form

The contact form accepts the following information:

Name
Email
Phone Number
Message

When the form is submitted, Flask processes the submitted data using the /form-entry POST route.

🔮 Future Improvements
Add a database to store blog posts.
Implement an admin dashboard to manage blog posts.
Add user authentication.
Store contact form submissions in a database.
Add search and category filtering.
Improve error handling and form validation.
Deploy the application online.


⭐ If you like this project, consider giving it a star on GitHub!

Built with Python and Flask ❤️
