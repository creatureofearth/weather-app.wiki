# Project overview

### Syncing code

Make sure your local repository is up-to-date with the remote repository.

**Important: ``git pull`` does NOT overwrite your files**
```bash
git pull origin main
```

You will also need to install new packages added just for this one time only - you will only need to sync your code after this

```bash
# Will automatically pull from the package.json file
npm install
```

### Starting a development server

Start a development server. Allow some time for it to compile - it won't be instant!

```bash
npm run dev
```

If it successfully compiles, you should see output in the terminal which gives you URLs to view the app in the browser. Use the **local url** to view the app.

```bash
You can view the application in browser.

# Port number may be different to yours (8080)
Local:            http://localhost:8080
On Your Network:  http://10.103.74.217:8080
```

### Working on the app

As this is for a mobile app, I would recommend developing with the app window as narrow as possible - this is an easy way to 'emulate' a mobile app and will make sure you're coding with that screen size in mind.

<img src="https://user-images.githubusercontent.com/98782899/224176040-fd2eabeb-46e0-4464-b4cb-fdee30e281f8.png" width="700" height="500">

### Saving your code

When you save your files as normal (ctrl+s), it will **only be saved on your local repository**, meaning **only you** will be able to see any changes you've made to the code.

In order to upload your code to the remote repository for everyone to see, you will need to use git to push the changes.

```bash
# Stage all changed/added files ready for upload
git add .

# Create a snapshot of the staged changes
# It's best to add a short, descriptive phrase that sums up the changes eg. git commit -m 'added scrolling component'
git commit -m 'commit name'

# Push to the remote repository
git push origin main
```

### Saving your code: conflict

In the case where you're editing a file, and someone has pushed code to the remote repository that has made changes to the file you're working on, an error will be produced when you try to push your changes.
```bash
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/danpowellb/weather-app.git'
hint: Updates were rejected because the remote contains work that you do
hint: not have locally. This is usually caused by another repository pushing
hint: to the same ref. You may want to first integrate the remote changes
hint: (e.g., 'git pull ...') before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```
You will first need to pull from the remote repository
```bash
git pull origin main
```
One of two things will happen:

1. 

When you go to save your file (ctrl+s), you'll be prompted to compare the difference between your file and the updated file.

<img src="https://user-images.githubusercontent.com/98782899/224183608-daf30f9a-77c5-4909-b8e5-3765df6150e9.png" width="600" height="200">

It should bring up two windows side-by-side. The left hand-side shows the incoming changes in the remote repository, and the right hand-side shows your file. It will highlight anything different between the two files. 

It will be up to you to either:
* Integrate the changes
* Discard the changes in your own file

In this case, you can edit the window on the right and complete the changes by clicking the tick in the top right.

<img src="https://user-images.githubusercontent.com/98782899/224184180-6e2190e6-dca4-48d4-a18c-2637272f38c3.png" width="700" height="400">


**OR**

2.

It should bring up two windows side-by-side and a third window at the bottom. The left hand-side shows the incoming changes in the remote repository, and the right hand-side shows your file. It will highlight anything different between the two files.

In this case, you can edit the 'result' window on the bottom and complete the changes by clicking 'complete merge'

<img src="https://user-images.githubusercontent.com/98782899/224185847-3904026f-f48c-4ff4-8ad5-c2a5ae66e8c5.png" width="700" height="400">

**It would be helpful to let the group know of any conflicts so we can make sure things go smoothly :)**








