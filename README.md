# BatterySaver
Conserves laptop battery by starting/stopping services and processes

Taken from archive at https://archive.codeplex.com/?p=batterysaver

See license.json for license.. licensed under MS-PL

## Setup

BatterySaver runs as administrator, and so does everything it starts. Install it,
and keep any programs or scripts used by `StartProcess` actions, in folders that only
administrators can change, such as `C:\Program Files\BatterySaver`. This includes `config.xml`.

`config.xml` is an example. To run your own script when switching to AC power, put it in
`C:\Program Files\BatterySaver\Scripts` and uncomment the `StartProcess` example.


![image](https://user-images.githubusercontent.com/5757188/138304256-ab67645a-75e5-44a2-9aa7-463b9bb389d4.png)

![image](https://user-images.githubusercontent.com/5757188/138304298-9d614874-6cc1-4ecf-8b9a-9957e28c392a.png)

![image](https://user-images.githubusercontent.com/5757188/138304366-ac79789c-8b25-4fea-b96e-8dc145d1b737.png)

