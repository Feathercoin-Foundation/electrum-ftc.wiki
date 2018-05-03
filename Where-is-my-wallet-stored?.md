## Introduction

The default wallet file is called default_wallet and is created when you first run the application and is located in the /wallets folder. 

## Old

The **original** Electrum stores the wallet the following locations (for reference only):

On Windows: `\Users\YourUserName\AppData\Roaming\Electrum\wallets` (or `%APPDATA%\Electrum\wallets`)

On Mac: `~/.electrum`

On Linux: `~/.electrum`


## New

Since [this](https://github.com/Feathercoin-Foundation/electrum-ftc/commit/e7cf8c26143f195933faa14c187d49a50830237b) commit, however, Electrum-FTC stores the wallet in a **different** location to respect the `XDG_DATA_HOME` standard. Most likely, this means your Electrum-FTC wallets are stored as follows:

On Windows: `%APPDATA%\Electrum\wallets`

On Mac: `~/.local/share/electrum-ftc`

On Linux: `~/.local/share/electrum-ftc`
