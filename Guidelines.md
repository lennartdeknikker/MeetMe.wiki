# Git Guidelines
These guidelines are partly copied from our other project: [orbit-ai](https://github.com/SqueezyDough/orbit-ai/wiki/Guidelines)

## Commits
To commit a feature, you'll first have to create a branch from the master. When creating a new branch type the following command in the terminal:

`git checkout -b <#issuenr-your-feature-name>`

After creating a new branch, it only exists locally. To publish the new branch, use

`git push -u origin <#issuenr-your-feature-name>`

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
We use es6 for our javascript.

# Template engine
We use ejs as our template engine. For more guidelines see the [ejs documentation](https://ejs.co/)

# CSS guidelines
We will group our CSS properties by type. The following example from [CSS Tricks](https://css-tricks.com/poll-results-how-do-you-order-your-css-properties/) shows what this looks like:
```
.selector {
  /* Positioning */
  position: absolute;
  z-index: 10;
  top: 0;
  right: 0;

  /* Display & Box Model */
  display: inline-block;
  overflow: hidden;
  box-sizing: border-box;
  width: 100px;
  height: 100px;
  padding: 10px;
  border: 10px solid #333;
  margin: 10px;

  /* Color */
  background: #000;
  color: #fff
  
  /* Text */
  font-family: sans-serif;
  font-size: 16px;
  line-height: 1.4;
  text-align: right;

  /* Other */
  cursor: pointer;
}
```
When changing the style from a element that is inside another element (like ```a img{```) or editing a class or id from another element we will nest them like the following example:
```
nav {
    background-color: white;
}

    nav a {
        color: #d0006f;

        font-weight: bold;
        text-decoration: none;
    }

        nav a:nth-child(2) img {
            width: 7.5em;
        }
```
