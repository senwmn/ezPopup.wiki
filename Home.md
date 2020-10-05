# ezPopup guide
Welcome to the ezPopup guide, I hope you enjoy and find my plugin useful.

### Getting started
To include ezPopup in your web project, simply add the following hosted links:

CSS => https://bit.ly/3jx51Oh  
JS =>  https://bit.ly/3d7dDbR

Or alternatively **[download](https://github.com/senwmn/ezPopup/archive/main.zip) a clone** of this project and manually link them in your project.


***

1. Link your own local .js file and create a new object of the ezPopup class:

    `let variableName = new ezPopup({});`
`let variableName = new ezPopup({`
  
    Leaving blank will automatically override with the default options, **see more here**.

2. Add content you want to appear in your popup either manually inside the 'content' value **or** referring from a HTML block:

    ### Manually insert
    `  
    let variableName = new ezPopup({     
        content: 'content to appear in my popup'
      });`

    ### Or grab from HTML structure
    `<div class="ez" id="test">`   
      `content to appear in my popup`   
      `<img src="path/to/image/image.jpg" alt="">`  
    `</div>`

      `barba.init({
  transitions: [
    {
      name: "home",
      sync: true,
      to: {
        namespace: ['home']
      },
      once() {},
      leave() {},
      enter() {}
    }, {
      name: "fade",
      to: {
        namespace: ['fade']
      },
      leave() {},
      enter() {}
    }
  ]
});`

    



 