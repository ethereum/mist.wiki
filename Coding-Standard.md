These guidelines apply to the Mist and Wallet Dapp codebases.

* Use 4-space indentation within all source code files. Use spaces instead of tabs.
* IPC event names should be prefixed appropriately:
  * IPC events sent from the backend to the UI frontend should be prefixed with `uiAction`, e.g. `uiAction_syncStatus`.
  * IPC events sent from the UI frontend to the backend should be prefixed according to the category they fall in, e.g. `ipcProvider-write`.



