Reflection Prompts:
Was there something that you really struggled with and had to come up with a creative solution for?
   The daunting task of coming up with seed data - I ended up creating a couple of randomizers and standard formatting variables and running them 
 through a loop and generating seeds on db:seed execution, at the moment they're needed

Is there any code logic or syntax that you're proud of? Is there any code that works, but you think could use improvement? Explain why.
   I'm super proud of the seed generator functions - as of the last testing everything works, some endpoints can be improved on by transitioning to 
  an eager load. Some endpoints can also be improved by migrating some logic shared between them into a helper function or middleware for them to 
  all reference. The seed generator logic for the random number gen function should be moved into another js file for the seeders to reference and 
  tweaked to account for the different seeds using it.
  Is there any section of code that you think is particularly clean/maintainable?

Was there anything you did to make the code DRYer?
   I attempted to consolidate as many similar functions together, adding logic to differentiate unique expectations dependent on what endpoint was 
  calling it.

What did you struggle with most during the project (time management, querying, etc.)? What lessons will you carry with you to your next project to reduce that struggle?
   I struggled in the beginning with associations and how exactly to use them in conjunction with aliasing. 

What did you learn about yourself as a solo programmer?
   Nothing new about myself was gleaned, just reinforced how much I enjoy working with code.

Were there any tools that you used to improve your workflow?
   ---

Is there something you would have done differently if you were to do it over again?
   I would have done meetUp probably instead

Is there something you would like to have done but didn't have the time to do? How would you have approached that feature or task?
   With the postman tests given to us, I wrote test scripts. I wish I would've had time to also do meetUp so I could write the scripts for them 
  too. It was a lot of fun for Airbnb :)

Was there a moment that you wanted to give up, but you pushed through? How did you keep yourself going?
   no...

Is there something that you're excited about working on more in the future?
   I'm excited to learn how to start fleshing out the front-end side of this clone so I can apply that knowledge on some side projects I have going :)

What did you learn about backend development?
   SQL syntax, sqlite3 syntax/commands, PSQL syntax, database structure, database manipulation, sequelize syntax, sequelize-cli syntax/commands

What parts of backend development are a good fit with your interests and goals? What parts are not?
   Nothing about knowing backend development is a bad thing for my goals, only helps

If you were given a similar project to do now, do you think you could do it independently without an instructor? If not, how can you approach the next project with that in mind as one of your project completion goals?
   I'm currently working on building up the backend for a side project that I intend to have an end product. So yes, I am doing so right now with 
  me being the one to give me the project to do.

What other features can you add to your project?
   Pagination and filtering abilities on more endpoints than GET /spots
   Ability to delete user account
   Ability to edit user account

Is there any advice you could give to another developer looking to do the same thing as you?
   Pay close attention to the documentation provided during the building process. If you have a question about how to implement something or about a bug, ask someone. Test, test, and test some more, think it's working perfectly? Test 3 more times to make sure, fresh db every test
