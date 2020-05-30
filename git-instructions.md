Create your own branch each time that you work on something:

$git pull
$git checkout -b "my_feature"
$cd src
$git init
$git add .

After you finish working:

$git status
$git add .
$git commit -m "commit message"
$git push --set-upstream origin my_feature

After pushing your branch up, do a pull request.
🚀