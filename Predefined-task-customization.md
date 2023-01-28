* [Сustomizing default build task](#сustomizing-default-build-task)
* [Multiple tasks](#multiple-tasks)
* [Customize preLaunchTask](#customize-prelaunchtask)
* [Multiple launch configurations](#multiple-launch-configurations)

## Сustomizing default build task

Для кастомизации таски сборки, в Visual Studio Code откройте command palette (on Windows and Linux `ctrl + shift + P`, on MacOS `command + shift + P`). Набирите в поиске `Configure Default Build Task`:

![](img/img1.png)

В списке выберите `dotnet-meteor: Build`:

![](img/img2.png)

В вашем проекте появиться новый файл `tasks.json`:
```
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "dotnet-meteor.task",
			"target": "Build",
			"problemMatcher": [],
			"label": "dotnet-meteor: Build",
			"group": {
				"kind": "build",
				"isDefault": true
			}
		}
	]
}
```
Вы можете добавить свои параметры для MSBuild, добавив опцию `args`:
```
"type": "dotnet-meteor.task",
"target": "Build",
"problemMatcher": [],
"label": "dotnet-meteor: Build",
"args": [
	"-p:MyCustomBuildOption=value"
],
"group": {
    "kind": "build",
    "isDefault": true
}
```
Также вы можете изменить свойство `target` на `Publish`. Тогда перед запуском будет выполнятья команда `dotnet publish` вместо `dotnet build`. Этим удобно пользоваться, когда вы хотите собрать финальную версию приложения для публикации.

## Multiple tasks

Если вы хотите создать несколько task с разными настройками, просто продублируете стандартную `dotnet-meteor.task` необходимое количетсво раз:
```
{
	"version": "2.0.0",
	"tasks": [
		{   //Default build task
			"type": "dotnet-meteor.task",
			"target": "Build",
			"problemMatcher": [],
			"label": "dotnet-meteor: Build",
			"group": {
				"kind": "build",
				"isDefault": true
			}
		},
        {   //Custom publish task
			"type": "dotnet-meteor.task",
			"target": "Publish",
			"problemMatcher": [],
            "args": [ "-p:MyReleaseProperty=value" ],
			"label": "Custom publish task"
		}
	]
}
```
Task `dotnet-meteor: Build` будет выполняться перед запуском приложения. Чтобы запустить `Custom publish task`, в command palette напишите `Run Task`. Из предложенного списка вы можете запустить `Custom publish task`:

![](img/img3.png)

## Customize preLaunchTask

Создайте [launch.json файл](https://github.com/JaneySprings/DotNet.Meteor/blob/main/README.md). По умолчанию создается стандартный шаблон:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": ".NET Meteor Debugger",
            "type": "dotnet-meteor.debugger",
            "request": "launch",
            "preLaunchTask": "dotnet-meteor: Build"
        }
    ]
}
```
Вы можете изменить значение свойства `preLaunchTask` на имя вашей кастомной task. Например создадим новую task в файле `tasks.json`
```
{
	"version": "2.0.0",
	"tasks": [
		{
			"type": "dotnet-meteor.task",
			"target": "Build",
			"problemMatcher": [],
			"label": "My custom task",
            "args": [ "-p:MyCustomProperty=value" ],
		}
	]
}
```
Теперь мы можем запускать ее перез запуском приложения, изменив свойство `preLaunchTask` в файле `launch.json`:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": ".NET Meteor Debugger",
            "type": "dotnet-meteor.debugger",
            "request": "launch",
            "preLaunchTask": "My custom task"
        }
    ]
}
```
Вы также можете полностью убрать `preLaunchTask` и собирать проект сами, когда вам нужно:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": ".NET Meteor Debugger",
            "type": "dotnet-meteor.debugger",
            "request": "launch"
        }
    ]
}
```

## Multiple launch configurations

Вы можете создать несколько launch конфигураций для разных сценариев:
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": ".NET Meteor (no build)",
            "type": "dotnet-meteor.debugger",
            "request": "launch"
        },
        {
            "name": ".NET Meteor (custom build)",
            "type": "dotnet-meteor.debugger",
            "request": "launch",
            "preLaunchTask": "My custom task"
        },
        {
            "name": ".NET Meteor (pair to Mac)",
            "type": "dotnet-meteor.debugger",
            "request": "launch",
            "preLaunchTask": "My custom task 2"
        }
    ]
}
```
Откройте `Run and debug` секцию в боковой панели и выберите нужную конфигурацию из списка:

![](img/img4.png)
