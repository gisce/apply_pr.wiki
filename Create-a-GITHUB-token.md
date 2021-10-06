From `Settings` go to `Developer Settings` and, under `Personal access tokens`, click on `Generate new token`.

- Select `No expiration`.
- Choose a name for the token and ensure you have marked the following rights:

file:///home/david/Im%C3%A1genes/Captura%20de%20pantalla%20de%202021-10-06%2010-23-30.png

- Generate the token.

Copy your token hash and export it on your `.bashrc` file so you can use it when deploying a pull request with `apply_pr`.

```
export GITHUB_TOKEN=xxxxxxxxxxxxxxxxxxxxxxxx
```

Reboot your session or use `source ~/.bashrc` to import the GITHUB_TOKEN.