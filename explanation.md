# Project Structure

server.js -- Express backend and Vision API integration
views/index.ejs -- HTML upload form
views/results.ejs -- Displays the detected labels
public/style.css -- Website styling
package.json -- Dependencies and start command
app.yaml -- Google App Engine configurations
.gcloudignore -- Excludes unnecessary deployment files

# HTML Image Upload Form

The frontend uses the HTML form defined in views/index.ejs. Users select a JPG or PNG image and submit it using a POST request to /analyze. 

multipart/form-data transfers the image from the browser to the Express backend.

# Node.js and Express Backend

Our backend is implemented in server.js.

Express handles two main routes:
* GET/  Displays the image upload page
* POST/analyze  Receives the uploaded image, calls Google Cloud Vision API, and returns the results.

We used Multer from Tip 2 to process file uploads --> Images are stored temporarily in memory instead of being saved to the server's filesystem.

# Google Cloud Vision API

We intergrated the official @google-cloud/vision Node.js client library:

The backend creates an ImageAnnotatorClient and calls its labelDetection() method with the uploaded image data. Google Cloud Vision analyzes the image and returns label annotations. These annotations contain descriptions and confidence scores indicating how confidently the service recognizes each label.

# Processing and Displaying Results

After receiving the response, the backend extracts each label's description and confidence score. The scores are then converted into percentages and sorted in descending order.

The app then uses views/results.ejs to generate a HTML page showing the labels, confidence percentages, and visual progress bars.
