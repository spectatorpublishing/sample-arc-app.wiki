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
        - On pagebuilder, create a new page (with `/homepage` as the URI) and add `Home.jsx` as a block to the page. Publish the page.
        - Ensure that you can see the page at `http://localhost`

2. Create content source to get 10 recent authors from spectator
	- I.e. `content/sources/author-service.js`
        - Look under `content/sources` on the spec website's codebase to see an example content source
        - [View the arc author API documentation here](https://spectator.arcpublishing.com/alc/docs/swagger/?url=./arc-products/authors.json)

3. Connect the content source to the React project using `GlobalAuthorData.js`:
        - Create a file called `GlobalAuthorData.js` under `features/GlobalData/`, and paste in:
```js
import React from "react"
import { useContent } from "fusion:content";

const GlobalAuthorData = fetchArgs => WrappedComponent =>
  function WrapComponent(props) {
    const { source, query, filter } = fetchArgs;
    const authorData = useContent({
      source: source,
      query: query,
    });

    return (
      <WrappedComponent {...props} authorData={authorData} source={source} />
    );
  };
  
  export default GlobalAuthorData;
```

This is a custom built react hook that wraps the react component it is called on with the data that we get from the `useContent()` function. The `useContent()` function is a built-in fusion function which allows us to directly get data from content sources without using resolvers/templates.

In the `Home.jsx` file, you can import the `GlobalAuthorData` function and then call it like so:

```js
const AuthorsWithData = GlobalAuthorData({
    source: "author-service",
    query: {},
    filter: authorFilter
  })(SourcesList);
```
Replace the reference to `SourcesList` in the React code with `AuthorsWithData` (this is our new wrapped component).

Now that you have the data in `SourcesList` (as `props.articleData`), display the data dynamically on the site.

4. 