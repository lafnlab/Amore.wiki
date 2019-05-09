`functions.php`

   `function makeid($newid)` creates a 10 character string based on 0 - 9, and upper and lowercase Latin and Cyrillic alphabets. Created because regulary alphanumeric ids are so banal o_0 *In a future version of Amore, this will be supplemented by a function that create standard numeric and/or alphanumeric ids.* 

   `function nicetext($text)` sanitizes output from forms by removing lead and trailing whitespace, escaping some characters, and converting others to html entities. This gets done after a form is submitted, but before it's sent to the database. *It's still a work in progress.*

   `function header_message($message)` displays an html `<div>` near the top of the page to display an error or other important message.
   
   `function redirect($location)` redirects a user to another page.
   
   `function user_age($userage)` calculates a user's age based on the supplied date of birth. Depending on how Amore is setup, it may exclude potential users because they are too young or too old.
   
   `function short_url($url)` gets rid of https:// and http:// from the beginning of URLs.
   
   `function timediff($time)` was intended to make nice looking time references (i.e. a day ago, last week, a year ago, but it's cumbersome and doesn't work correctly. It will be updated in the future.
   
   `function user_quantity($users)` counts and returns the number of user accounts on the instance.
   
   `function users_half_year($sometimes_users)` counts and returns the number of user accounts that have been active on the instance during the past six months.
   
   `function users_past_month($active_users)` counts and returns the number ofuser accounts that have been active on the instance during the past month.
   
   `function post_quantity($posts)` counts and returns the number of posts on the instance.