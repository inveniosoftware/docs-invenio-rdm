# Commits, pull requests and reviews

## Commits

#### Logical commits

Please create logical separate commits. This is important to be able to track
changes over time and understand how a change relates to other parts of the
code.

Already made 20 step-by-step commits today? In a nutshell you can fix these
by using *rebasing*. Here are some helpful commands:

```console
# Rebase your commits - squash/fixup/reword/edit/reorder etc.
git rebase --interactive <sha>

# Reset your commit index, but leave the files unchanged
git reset <sha>

# Interactive add parts of files to a commit
git add --patch
```

####  Linear history

Our branches follow a linear commit history, meaning that
we use *rebasing* instead of e.g. *merge commits*. In a nutshell this
translates into:

```console
git fetch <remote>
git rebase --interactive <remote>/master
```

#### Commit message

!!! tip  "It's about content"

    Commit message is first and foremost about the content. You are communicating
    with fellow developers:

    - Be clear and brief - it's a summary.
    - Focus on **what** and especially **why**.

#### Message format

We follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
specification. A commit message is structured as follows:

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

**Header**

- `type` describes the kind of change:
    - `feat`: a new feature
    - `fix`: a bug fix
    - `docs`: documentation only changes
    - `refactor`: a code change that neither fixes a bug nor adds a feature
    - `perf`: a code change that improves performance
    - `test`: adding or correcting tests
    - `build`: changes to the build system or dependencies
    - `ci`: changes to the CI configuration
    - `chore`: other changes that don't modify source or test files
    - `revert`: reverts a previous commit
- `scope` is optional and indicates the component affected, e.g. `fix(search): ...`.
- `description` is a short summary of the change:
    - use the imperative mood ("add", not "added" or "adds")
    - start with a lowercase letter
    - do not end with a period
- Keep the whole header under 72 characters (aim for 50).

**Body**

- Separate the body from the header with a blank line.
- Explain **what** and **why** rather than how. Bullet points are welcome.
- Wrap the body at 72 characters.

**Footers**

- Separate footers from the body with a blank line.
- Mark breaking changes with a `BREAKING CHANGE: <description>` footer,
  and/or with a `!` after the type/scope (e.g. `feat(api)!: ...`).
- Reference issues, e.g. `Closes #123`.
- Give credit to co-authors with `Co-authored-by: Name <email>`. This is the only
  Git signature we use.

For more advice on writing good messages, see
[How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/).

#### Message example

```
feat(search): add sorting by publication date

* Add a "publication date" sort option to the records search
  configuration and expose it in the search UI.

* Explain the problem that this commit is solving. Focus on why you
  are making this change as opposed to how (the code explains that).
  Are there side effects or other unintuitive consequences of this
  change? Here's the place to explain them.

* Wrap the body at 72 characters.

BREAKING CHANGE: the `sort` query parameter no longer accepts `date`,
use `publication-date` instead.
Closes #123
Co-authored-by: John Doe <john.doe@example.com>
```

## Pull requests

!!! tip "Discuss first, code later"

    See our [development process](../process.md). Please reach out to discuss
    your idea first and align on design with the community. This avoids
    duplicated and wasted  efforts.


When making your pull request, please keep the following in mind:

- Commits: Follow above guidelines.
- Add tests and don't decrease test coverage.
- Add documentation.
- Follow our best practices:
    - [Translation strings](../../translations/i18n.md)
    - [CSS/JS](css-js.md) and [React](react.md)
    - [Web accessibility](accessibility.md)
    - [User interface](ui.md)
- Identify the [copyright holder(s)](../../copyright-policy.md) and update copyright headers for touched files (>15 lines contributions).
- New third-party code (copy/pasted source code or new dependencies) requires approval from architect or maintainer.
- 🟢 Green light on all GitHub status checks is required in order to merge your
  PR.

### Third-party code/dependencies

If you're adding third-party code, please reach out to an
[architect](https://github.com/orgs/inveniosoftware/teams/architects).

Third-party code must be licensed with a permissive open source license (MIT,
BSD, Apache, LGPL are accepted, while GPL and AGPL are not accepted) and the
license conditions must be respected (usually means you must maintain the
copyright notice).

InvenioRDM has 200+ Python dependencies and then we're not even counting the
NPM packages. Each dependency has the potential to break InvenioRDM. Therefore
a third-party dependency must be careful evaluated if before being added.

## Reviews

Reviews are a very important part of the development process, but also has the potential to lead to conflicts among developers.

Follow these guidelines to minimize the risk of conflicts:

#### Code of conduct

We expect everyone to comply with our [code of conduct](../../code-of-conduct.md) - be open, inclusive, considerate and respectful.

- *Reviewer*: Be respectful of the effort (often the labour was completed simply for the good of the community).
- *Creator*: Be receptive to constructive comments and criticism (the reviews are labour intensive and serves to produce a better product and development for the community).

#### Prefix your review comments

Prefix your review comments with one of the tags from the scale. This helps
the creator to understand the importance of your comment.

1. **Comment/Doubt/Question**: exactly that. A doubt, a question or a comment.

2. **Minor**: a change that the reviewer thinks might need change. However, it
  is not blocking, it is up to the developer to choose if and how to change
  it. It can be merged!

3. **Moderate/Normal (Default)**: a change that requires further discussion
  (e.g. breaking changes). It cannot be merged, unless explicitly stated by
  the reviewer (e.g. choose a solution proposed by the reviewer and implement
  it). Depending on the nature of the change a new review might be needed,
  use common sense.

4. **Major**: a change that needs further discussion, probably a chat. Even the
  opinion of an architect. It has high implications. It cannot be merged. Use
  *major* with caution.

5. **Shelved**: a suggestion that will be treated later on as part of a
  different issue. It is a good practice to reference the issue. Note that
  any of the previous (comment, minor, moderate and major) can be shelved if
  agreed by the PR creator and the reviewer.

#### Use emojis

Be polite and use emojis in your comments. This helps add a tiny bit of the
nonverbal and paraverbal communication back into text-based messsage (the
nonverbal/paraverbal part of message accounts for as much as 90% of a message).

#### Approval

Absence of approval means a pull request has not yet approved.

**Request changes**

❌ DON'T USE

GitHub allows a reviewer to "request changes". We do not use this feature.
Instead a reviewer should use the review comment scale above.

The only accepted use of the request changes features is e.g. for an architect
to block the merge of a PR in case there's a risk another maintainer might
merge the PR (e.g. missing to see a recent comment). It's important to
understand this is only in case of emergencies and urgent timing issues.
