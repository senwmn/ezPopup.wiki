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
    Leaving blank will automatically override with the default options, **see more here**.

2. Add content you want to appear in your popup either manually inside the 'content' value **or** referring from a HTML block:

    ### Manually insert
    `  
    let variableName = new ezPopup({     
        content: 'content to appear in my popup'
      });`

    ### Grab from HTML structure
`   <div class="ez" id="test">
        Lorem ipsum, dolor sit amet consectetur adipisicing elit. Repellat, error iure! Molestias corrupti aspernatur commodi voluptatum ut. Aut sit, facilis earum aperiam ad, sed necessitatibus vel ducimus sequi debitis obcaecati, molestiae nulla beatae deserunt non recusandae libero quae! Debitis praesentium maxime cumque nulla. Atque quis distinctio perspiciatis sed consequatur eum accusamus, soluta asperiores, facilis consectetur doloribus quos! Soluta alias nemo similique animi reiciendis expedita repellat. Obcaecati quibusdam, eveniet alias quasi dolore nobis vero, perferendis consequuntur accusantium voluptates, a minima. Quaerat quos tempora quasi maxime, libero nostrum beatae cupiditate doloremque vel aut molestiae. Accusantium facere, molestias repudiandae ipsa eius cumque tempore vero voluptatem blanditiis ad nulla veritatis recusandae, velit sit saepe iste dicta? Delectus commodi modi dignissimos, inventore asperiores assumenda itaque. Sed minima unde voluptatibus deleniti neque consequuntur doloremque esse, assumenda possimus. Necessitatibus atque nostrum omnis, fugit deserunt minima adipisci doloribus porro quia nesciunt repellendus? Ut id minima delectus inventore rem.
        <img src="path/to/image/image.jpg" alt="">
    </div>`



 