### PR Title

```
<your-name>:<few-words-description-of-what-the-PR-does>
```

Example:

```
Prof: User reset password
```

### PR Body

We use the following PR naming convention:

```
#### What does this PR 
<what-changes-you-made-and-what-the-PR-achieves>

#### Any background context?
<things that would not be easy to find out based on code inputted>

#### Manual Testing Steps
<steps we should take in order to test the feature added>

#### Screenshots:
<new UI added etc>

#### Relevant Trello Tickets
- [Ticket 1](http://some.com)

```

Each of these should be written as bulleted lists


Examples:
#### What does this PR 
- adds a new page that allows users to input new password
- updates Webpack config to accept a dynamic route 
- makes Auth component more reuseable

#### Any background context?
- this page handles the last part of the reset password flow. This happens after the user clicks on the link from their email

#### Manual Testing Steps
- fetch the branch
- checkout to the branch
- start dev server via `yarn run dev`
- goto to `/reset-password/{anything-can-go-here}
- you should see the reset password UI

#### Screenshots:
<new UI added etc>

#### Relevant Trello Tickets
- [Ticket 1](http://some.com)
