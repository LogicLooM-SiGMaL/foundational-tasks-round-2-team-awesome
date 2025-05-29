# Please write your answers for Task 1B here ...
## Activity 1b
### Activity 1

Create a new repository named {{your_github_username}}.github.io, set its visibility to public. After creating the repository, you'll be given a URL, like https://github.com/{{your_github_username}}/{{your_github_username}}.github.io. Go to settings and publish it using Github pages. Let us know your page link.  
  
Page Link: https://daineo.github.io

### Activity 2
Now, create a folder in your local machine, open the terminal and run  

mkdir foldername  
cd foldername  
code .  
This opens the VSCode. Create 2 new files inside the folder named index.html & readme.md. Open the index file and add a basic code structure. The readme file when previewed should show a heading followed by an image. Now, initialize the git repository, add your files, commit and push to GitHub. Type your code below.  

1. Terminal Commands  
  
mkdir my-website  
cd my-website  
code .  
  
2. Inside VS Code: Create these 2 files
   
index.html  

readme.md  

3. Contents of index.html
   
<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>My GitHub Page</title>  
</head>  
<body>  
  <h1>Hello, GitHub Pages!</h1>  
  <p>This is a simple static website hosted using GitHub Pages.</p>  
</body>  
</html>  
  
4. Contents of readme.md  
  
# My GitHub Website  

![Sample Image](https://via.placeholder.com/600x300.png?text=My+Website+Preview)  

5. Git Commands to Initialize, Commit, and Push  
 
git init  

git add .  

git commit -m "Add basic index.html and readme.md with image"  


git remote add origin https://github.com/daineo/daineo.github.io.git  


git branch -M main  

git push -u origin main  
