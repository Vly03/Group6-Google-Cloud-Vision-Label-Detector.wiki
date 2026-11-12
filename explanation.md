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