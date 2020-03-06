
The idea here is that we want make life easy for users by allowing them to enter URLs the way they enter them a hundred times a day in their web browser.  

Ideally, we would find an opensource URL conversion library that is easy to manage and well tested in production.  A series of our own greenfield regex's is not ideal, but we could eventually make that work.

When a user enters a URL on spacebase.co, if the user enters:

- [ ] https://www.mysite.com, it will remain https://www.mysite.com
- [ ] mysite.com, it will be converted to https://mysite.com
- [ ] mysite.com/foo, it will be converted to https://mysite.com/foo
- [ ] biff.mysite.com/bar&foo=baz&123=456, it will be converted to https://biff.mysite.com/bar


Back to [Design Specs](https://github.com/spacebase/spacebasenz/wikis/Design-Specs)
