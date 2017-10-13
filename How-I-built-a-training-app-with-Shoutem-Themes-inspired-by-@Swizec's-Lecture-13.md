Starting out building a training app 
Never built an app before so this will be fun!

Inspired by [@Swizec](https://github.com/Swizec)'s Lecture 13 and [the Commit app by Nathan Barry.](https://www.producthunt.com/posts/commit) With [Shoutem Themes](https://www.shoutem.com/).

One of my favorite iPad apps is the Commit app by Nathan Barry. I love its simplicity and I use it every day for work and home commitments. I want disabled skiers in Norway to be able to use it for weekly training so I will need to make some changes. Let's see...

I will follow @Swizec's [Lecture](https://school.shoutem.com/lectures/can-build-gorgeous-react-native-apps-shoutem-themes/) 13 (This is total copy/paste I didn´t write any of the text below, almost.)


## The necessary boilerplate
Here’s the React Native boilerplate I need to get started:

    `$ react-native init CommitApp --version=react-native@0.43.4`
    `$ cd CommitApp`
    `$ npm install --save @shoutem/ui @shoutem/theme lodash react-redux redux redux-logger redux-storage redux-storage-engine-reactnativeasyncstorage`
    `$ react-native link`


That gives me the needed dependencies: Shoutem libs for styling (will I need to install those? Buy them?), Lodash for data wrangling, Redux for state ("state" has something to do with storage of data, but on peoples device then? Or what?)
I also need to create a src/ and src/img directory. ("mkdir src" means "make directory source" I guess?)

    `$ mkdir src`
    `$ mkdir src/img`

And I should draw my background image and put it in src/img/background.jpg. I have a sketch of Arnold S that I think I will use.

Last boilerplate step is to gut index.ios.js and index.android.js and make the main component look like this:

![](http://olavea.com/wp-content/uploads/2017/10/commit_wesbos_2017_oct_html_—_CommitApp-code-eksempel-1.jpg)

Now let’s build that
     `<App />`

##Design 3 beautiful screens
Our app consists of 2 screens:
* viewing a Commitment
* viewing a completed Commitment
Commitments are objects following this shape

    `{`
    `commitment: "string",`
    `remindAt: "string",`
    `doneDates: [Date, Date, ...]`
    `}`

**commitment** is something you want to do every week, **remindAt** is when you want to be reminded, and **doneDates** is a list of timestamps when you tapped “YES DID IT”. We can derive the rest.

##1) View Commitment
The first screen lets users push the "I trained" button if they have trained this week.

##2) Completed Commitment
🙂

Look closely. The tiny doneToday function flips our <DisplayCommitment> component to a completed commitment. 
I am going to try and find that "tiny doneToday function "

All the necessary styling is already in our global theme and we turn it on by changing the styleName passed to <CircleButton>.


![](http://olavea.com/wp-content/uploads/2017/10/commit_wesbos_2017_oct_html_—_CommitApp-code-eksempel-2-600x220.jpg)



##Wire them together with Redux
That is a bit over my head, I will call it a day. Allof this was over my head, if you need to know, but it was fun.
