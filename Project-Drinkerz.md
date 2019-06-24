# Documentatie project-tech

## Choosing the Repository

We chose Kris' repository because he had made the most progress on his idividual project.
Kris made a lot of functions we could use in our team project and explained how they worked and the thoughtprocess behind it.

For every function/feature we made we created a new branches.
Because of this we had more then 20 branches.

Making all these branches helped us alot, because we each could make a feature without destroying another feature.

We used the templating engine EJS, because this was used in most individual projects and because we were most familiar with it.

Furthermore we chose to make our project about beer because we all like beer and two of our members already started their individual project with beer as their main subject.

## The collaboration

To work efficiently we decided to meet up at school everyday. This way we could ask eachother for help if needed.

After our first assessment, we had to make a few changes to our project. Since it wasn't possible for us to meet up at school everyday because of internships. We worked at home for the remainder of our project.

## Main goals

* Get a passing grade
* Learn to collaborate on a front-end project
* Learn more about server-side JS
* Learn more about back-end JS
* Create an operational dating web-application
* Learn about Github collaboration
* Learn how to fix merge conflicts

## Team rules

The rules we made within the team were:

* Be on time, or let the other team members know beforehand that you won't be.
* Let teammembers know if you can't seem to work something out so they can help.

## Eslint

The linter used for this app is Eslint, which is used for making the code comply to certain standards, making the code consistent and easier to understand and read when you're used to the standards.

The rules applied to Eslint are:

* Use let and const
* Functions
	* Function expressions / arrow functions
* Use object destructuring
* Use semi-colons
* Use double-quotes

### Our reasons behind the eslint rules

#### Use let and const

We used let and const because this way we'd generate less bugs.

#### Function expressions / arrow Functions

We used arrow functions for function expressions and nested functions so that our code would be more concise and clean.

#### Use object destructuring

We used object destructuring to make our code more concise and clean

#### Use semi-colons

We used semi-colons because we're more used to using semi-colons, and to easily know when declarations are closed.

#### Use double-quotes

Using double-qoutes was a preference of the team.

#### Extra rules
* Make use of hoisting to structure your code
* Make functions say what they're intended to do


If you want to contribute to our project please read our `CONTRIBUTING.md` which can be found in `docs/CONTRIBUTING.md`

The `.eslintrc` file extends the rules of the `recommended` config file. Which can be found [here](https://github.com/eslint/eslint/blob/master/conf/eslint-recommended.js).

## Rules for committing on github

### Branches
The `master` branch is always being deployed to the live environment, so everything on the master branch needs to be bug free. For development we use a `development` branch so all bugfixes and features get a last check before merging it with `master`.

### Features
A feature branch is branched off from the `development` branch and is formatted like: `feature/feature-name`.

### Bugfixes
A bugfix branch is branched off from the `development` branch and is formatted like: `bugfix/fix-name`.

### Commits
Always write your commits in present tense and prefix it with something.

A commit message should be:
* Start with a capital
* Descriptive
* Brief
* Use 10 words at max

Some examples:
```
# Fixing a bug:
git commit -m "Fix form submitting"

# Adding functionality:
git commit -m "Add a form for registering users"

# Changing functionality:
git commit -m "Change title of pages"
```

## Points of improvement

* The communication between the teammebers could be better, especially in the last srpint towards our re-examination. The team members were working a lot for their own, and didn't communicate a lot.
* The feedback towards out teammates could be  frequent and more clear. We didn't give a lot of feedback towards out teammembers, this only happened at the pull requests. And even then, this sometimes didn't happen.
* There could be more commits in github, sometimes there was a lot of code pushed in one commit. It is better when this is split in individual commits.
* In the last sprint towards our re-examination, some us forgot the details about our coding language, because it was a bit of a long time between exams. So some project used other manners of coding, this had to be fixed afterwards.
* Teammembers could ask more question, sometimes it wasn't clear if a teammember did understand something or not.

## End goals

* Cleaner code, wtih good universal code manners within our team.
* More research into our target group, and if something is necessary. Some features were cool and interesting, but not necessary.

## Learning moments

* We learned a lot about github, especially about fixing merge conflicts. This was, sometimes, a lot of work.
* We learned a lot about Nodejs, and some npm dependencies. It was fun to work with.
