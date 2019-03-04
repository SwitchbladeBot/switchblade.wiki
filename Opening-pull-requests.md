# Opening pull requests

First, you will need to [set up a development environment](https://github.com/SwitchbladeBot/switchblade#setting-up-a-development-environment). After that, you can follow these steps:

1. **Modify your code:** Add something or fix something like a command.
2. **Fixing standard:** All the files in the repository are formatted on the [JavaScript Standard Style](https://standardjs.com/). You can run `npm run test` to check the standards. You can also run `npm run fix` to fix some basic stuff like spaces, empty lines and so on.
3. Once you finished coding, and is appropriate to standards, you can push your code, if you are part of our organization, you have to create a new branch. If you are not, then you have to push your code to your Fork.

_**Please remember to keep the branch name lowercase-and-only-usa-dashes-to-separate-words (no spaces).**_ Example: `youtube-command`


4. **Pushing your code:** Push your local changes like this:
```bash
git add . // to add your files to the git
git commit "My commit"
git push
```
5. **Create your pull request:** After pushing your standard formatted code, you can now [create a pull request](https://github.com/SwitchbladeBot/switchblade/compare) selecting your branch or fork. Remember to describe in details what your change does or fixes, and remember to keep updated your code and fix requested changes or answer our reviews.
