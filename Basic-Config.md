This page shows you how can you tell xiamiautosign your `xiami.com` account and password.

## Configuration for `xiami.com`

In order to use xiamiautosign for xiami.com daily sign in, you must tell xiamiautosign your `xiami.com` account and password. And this is finished via config.json.

Open config.json with any text editor you like. Then you will see a big (giant, probably? Whatever, I guess it will become giant someday) JSON object. Let's call the object `config`, and this name will be used in text below. Your account is stored in `config.routine_list[0].actions[1].fill_content`, and your password is stored in `config.routine_list[0].actions[2].fill_content`.

Note that there isn't someplace reserved specially for account and password. Xiamiautosign treats the account and password input box just like any other input boxes else. By other words, xiamiautosign doesn't know what does the input value stands for. This is for better versatility, though this might make it more difficult to find the fields you need in the config file.