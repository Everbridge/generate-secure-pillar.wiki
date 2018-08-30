## What is this secure pillar of which you speak?
The Salt Stack pillar typically holds values which are used by Salt States as parameters, like config file values that are used in jinja templates and stuff like that.
The problem is that if you want to store secrets (passwords, API keys, etc.), they will be in plain text in your repository.
What would be ideal is if we could keep the secrets secret in the repo, but available to the running salt master.

### Keeping secrets secret
Salt Stack has the ability to render GPG data, which allows you to encrypt your secrets and keep the encrypted values in pillar, where they can be safely stored in a repository without giving anything away.

### GnuPG
