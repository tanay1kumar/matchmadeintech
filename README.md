# matchmadein.tech

Tinder for GitHub. Type in a username and get matched with developers who code like you do. Built by a team of four at Hack the North 2023, where it won Most Creative Use of GitHub. [Devpost](https://devpost.com/software/loveatfirst-tech)

The app reads your contribution count and the languages in your pinned repos through GitHub's GraphQL API. A k-means model trained on about 2,500 GitHub users puts you in a cluster, then shows you other people from it.

## Run it

The hosted version is offline. To run it locally you need Python 3.11, Node and a GitHub token.

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env   # add your token as PA_TOKEN
python server.py
```

Then in a second terminal:

```bash
cd frontend
npm install
npm start
```

Built with React, Flask and scikit-learn.
