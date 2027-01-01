# jms

Japan Made Simple website, served at https://apexforce-jp.github.io/jms/

The pages are built in the private repository apexforce-jp/eat-safe-japan. Its deploy writes
`jms-export.tar.gz` to its public site, and `.github/workflows/publish.yml` here fetches that file every
10 minutes and publishes it with GitHub Pages when it has changed. Nothing in this repository needs to be edited by hand.
