Starting out building a training app 
Never built an app before so this will be fun!

Inspired by @Swizec's Lecture 13 and [the Commit app by Nathan Barry.](https://www.producthunt.com/posts/commit) With Shoutem Themes.

One of my favorite iPad apps is the Commit app by Nathan Barry. I love its simplicity and I use it every day for work and home commitments. I want disabled skiers in Norway to be able to use it for weekly training so I will need to make some changes. Let's see...

I will follow @Swizec's [Lecture](https://school.shoutem.com/lectures/can-build-gorgeous-react-native-apps-shoutem-themes/) 13


## The necessary boilerplate
Here’s the React Native boilerplate I need to get started:

    `$ react-native init CommitApp --version=react-native@0.43.4`
    `$ cd CommitApp`
    `$ npm install --save @shoutem/ui @shoutem/theme lodash react-redux redux redux-logger redux-storage redux-storage-engine-reactnativeasyncstorage`
    `$ react-native link`


That gives me the needed dependencies: Shoutem libs for styling, Lodash for data wrangling, Redux for state.
I also need to create a src/ and src/img directory.

    `$ mkdir src`
    `$ mkdir src/img`

And I should draw my background image and put it in src/img/background.jpg. I have a sketch of Arnold S that I think I will use.

Last boilerplate step is to gut index.ios.js and index.android.js and make the main component look like this:





