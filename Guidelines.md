# Git Guidelines
## Commits
To commit a feature, you'll first have to create a branch from the master. When creating a new branch type the following command in the terminal:

`git co -b <#issuenr-your-feature-name>`

When working on your feature, try to commit regularly. To commit follow the following guideline:

`git commit -m "<prefixes your commit name>"`

### Prefixes
The commit message should complete this sentence: This commit will `<Your commit message>`.
Commits should always contains prefixes. First, you type the corresponding gitmoji. To learn more about Gitmopji's visit the [Gitmoji](https://gitmoji.carloscuesta.me) page. Then type what the commit does using a strong keyword like Add, Fix, Remove, Refactor, etc. The first letter is the only character that must and will be uppercase. Then type what the commit does.

#### Example commit message

`git commit -m ":recycle: Refactor sync form"`

## Advanced commits
Sometimes a short commit message doesn't cover all your changes. Now it's time to enter the vile VIM interface. Vim allows you to write better git commits. To write a commit message using vim type: `git commit`. This will open the VIM interface. On the first line write your biggest change. Then add a blank line followed by a list of other changes. 

### Example commit message using VIM

```
git commit -m ":recycle: Refactor sync form"

- Add tertiary button style
- Refactor sync partial
- Remove sync viewmodel
```

To exit the vile VIM press `escape` and then type `:wq`.

# JS guidelines
We use es6 for our javascript. The app follows a MVC structure. 

# Template engine
We use ejs as our template engine. For more guidelines see the [ejs documentation](https://ejs.co/)

# CSS guidelines
