# Steps to Create Arc Fusion Project
- Install the arc fusion cli `npm i -g @arc-fusion/cli`
- Make sure that docker is downloaded
- Create folder for project `mkdir sample-arc-app`
- Run ‘fusion init’ to get the basic project skeleton
- Add env keys (ask your EM) to the `.env` file
- Create a file under `mocks` called `user`, and paste in this information:
```
{
  "displayName": "Local Developer",
  "permissions": {
    "PageBuilder": {
      "global": [
        "W",
        "D",
        "P",
        "VRP",
        "ERP",
        "DT"
      ]
    }
  }
}
```
- Run `fusion start`, and ensure that you can go to `http://localhost/pagebuilder/pages/` and create a new page

Steps for transferring project from React to Arc
1. Copy and paste components from React project to Arc
	- Place components in components/features/{name of page}

2. Create content source to get 10 recent authors from spectator
	- I.e. `content/sources/author-service.js`
        - [View the arc author API documentation here](https://spectator.arcpublishing.com/alc/docs/swagger/?url=./arc-products/authors.json)

3. 