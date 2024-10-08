# Static Website Creation

## HTML, CSS, and JavaScript Pages
Created three main pages:
- **Home Page**: Introduction and overview of the site.
## Index.html

The `index.html` page is the main landing page of the Insightify website, designed to introduce visitors to the company's mission, services, and recent innovations.

### Head Section

The head section contains meta information and external resources required for the website to function properly. This includes:

- **Meta Tags**: Ensures proper text encoding and responsive behavior on various screen sizes, enhancing the mobile user experience.
- **Page Title**: The title displayed on the browser tab is set as "Insightify - Advanced Computer Vision Solutions" for branding and search engine optimization.
- **External Resources**: Google Fonts (Poppins and Roboto) and Bootstrap CSS are included to ensure modern typography and layout flexibility.
- **Custom Stylesheet**: The `style.css` file is linked to ensure custom styles and branding are applied consistently throughout the website.

### Navbar

The navigation bar is fixed at the top of the page, ensuring that users can access important sections (Home, About, Services, Contact) easily, even as they scroll down. Key elements include:

- **Logo**: The "Insightify" logo is placed prominently on the left for brand identity.
- **Navigation Links**: Links to the most important sections of the website: Home, About Us, Services, and Contact. These links adapt for mobile devices by collapsing into a hamburger menu.

### Hero Section

The hero section is the most visually impactful part of the homepage. It covers the full screen and includes:

- **Background Image**: A large, professional background image that conveys the high-tech nature of the business.
- **Headline**: A bold, engaging headline: "Empowering Industries with Visionary AI Solutions."
- **Call-to-Action Button**: A clear, actionable button ("Explore Our Solutions") that leads users to the services section.

The goal of this section is to immediately grab the visitor’s attention and communicate the core mission of Insightify.

### Services Section

This section highlights Insightify’s core offerings using a card-based layout. Each service is presented as follows:

- **Card Design**: Each service is encapsulated in its own card, which includes:
  - An image representing the service (e.g., Image Recognition, Video Analytics).
  - A brief description of the service and how it applies to various industries.

The services featured are:

1. **Image Recognition**: AI solutions for object detection and classification.
2. **Video Analytics**: Real-time analysis of video data for monitoring and insights.
3. **3D Vision and Depth Sensing**: Advanced solutions for autonomous vehicles and robotics.

The hover effects on these cards provide a dynamic feel, enhancing user engagement.

### Research & Innovations

This section provides information on Insightify’s latest innovations and research projects. It is divided into two key areas:

- **AI-Driven Object Tracking for Retail**: Focused on improving inventory management and security in retail environments.
- **Autonomous Vehicle Vision Systems**: Cutting-edge AI applications for improving the safety and accuracy of autonomous vehicle technologies.

This section keeps users updated on how Insightify is pushing boundaries in the field of computer vision.

### Client Logos Section

This section builds trust and credibility by showcasing the logos of industry leaders who are using Insightify’s services. Key features include:

- **Grayscale to Color Hover Effect**: Logos are initially shown in grayscale but change to full color when hovered over, providing an interactive user experience.
- **Brand Recognition**: This section serves as a visual cue that well-known brands trust Insightify for their computer vision needs.

### Footer

The footer provides copyright information and social media links, including:

- **Social Icons**: Icons for GitHub, Twitter, and Facebook are placed here, encouraging users to engage with Insightify on different platforms.
- **Design Consistency**: The dark footer background matches the navbar, providing a cohesive design feel.

### Floating Message Box

This interactive feature helps guide user engagement by displaying a small floating box 10 seconds after the page loads. It invites users to contact Insightify if they encounter any issues or need further assistance. This message fades out after a few seconds to avoid obstructing the user’s browsing experience.

- **About Page**: Background information.
- **Contact Page**: A contact form to capture user details.

## Bootstrap and JavaScript
- **Bootstrap** was used to ensure the website is mobile-friendly.
- **JavaScript interactions**:
   - Realigned navigation menu on window resizing.
   - This JavaScript file adds interactivity and responsiveness to the navbar of the Insightify website. It ensures that the navbar adapts its 
     background color based on screen size, enhancing the user experience for mobile and desktop users alike.

## CSS Design
## style.css 

The `style.css` file controls the design and appearance of the website, implementing custom styles to ensure brand consistency and a user-friendly interface.

## Color Scheme
The website uses a modern, clean color palette to create a professional and appealing design:

### Primary Colors:
- **Dark Background**: `#1C1C1E` for the navbar and footer, ensuring a strong contrast.
- **Bright Blue**: `#00A8E8` is used for buttons, links, and headings to highlight important areas.

### Text Colors:
- **White**: `#FFFFFF` is used on dark backgrounds (navbar, footer).
- **Black**: `#000000` is used for body text on lighter backgrounds for readability.

## Typography
The font choices are consistent and modern, ensuring readability:

- **Headings**: Use the `Poppins` font family, providing bold, clean typography for titles and important text.
- **Body Text**: Uses `Roboto`, a highly readable sans-serif font.
- **Font Weights**: Headings have heavier font weights to stand out, while the body text remains light and easy to read.

## Service Cards
The service cards feature subtle animations to enhance user interaction:

- **Image Hover Effect**: On hover, the card images zoom in slightly, drawing attention to the card.
- **Text Fade-In**: Card text appears with a smooth transition when hovered over, providing additional information.

These animations help create a more dynamic and engaging user experience.

## Button Styles
Call-to-action buttons are styled to ensure they are noticeable and interactive:

- **Default Button**: Features a white border and text, maintaining a clean, minimalist appearance.
- **Hover Effect**: On hover, buttons switch to the primary blue `#00A8E8`, signaling interactivity and drawing attention to the user action.

## Navbar
The navbar is designed to remain fixed at the top of the page for ease of navigation:

- **Dark Background**: A dark color `#1C1C1E` provides a professional look and allows the white text links to stand out.
- **Hover Transitions**: Links change color slightly on hover to signal interactivity.

## Responsive Design
The website is fully responsive, ensuring it works well on all devices:

- **Media Queries**: Custom media queries ensure that fonts, images, and layouts scale appropriately for smaller screen sizes (mobile and tablet devices).
- **Mobile Navbar**: The navbar collapses into a hamburger menu on smaller screens to improve navigation on mobile devices.


Screenshots of the pages:
- [Screenshot 1: Home Page]
<img width="1440" alt="Screenshot 2024-10-07 at 9 37 11 PM" src="https://github.com/user-attachments/assets/063fe51b-62a8-4f44-93bd-610a33ae1667">

- [Screenshot 2: About Page]
<img width="1440" alt="Screenshot 2024-10-07 at 9 40 43 PM" src="https://github.com/user-attachments/assets/a1d6014d-f8c9-4bc9-8b8b-04aae91ef36e">

- [Screenshot 3: Contact Page]
<img width="1440" alt="Screenshot 2024-10-07 at 9 41 09 PM" src="https://github.com/user-attachments/assets/f66e93f3-ba82-436a-afe6-ca617d5486ca">

