These were the defaults for saving files, we can always use them again.

`const electron = require('electron');`
`const userDataPath = (electron.app || electron.remote.app).getPath('userData');`