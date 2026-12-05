# TaskManagement

A simple Windows Forms task manager built with .NET 10. Add tasks, mark selected tasks as complete, and delete selected tasks. Tasks are saved to `tasks.txt` and loaded when the application starts.

## Requirements

- Windows
- .NET 10 SDK

## Run

From the repository root, run:

```powershell
dotnet run --project .\TaskManagement\TaskManagement.csproj
```

The project restores its NuGet dependencies, including Guna.UI2.WinForms, during the build.

## Usage

1. Enter a task in the text box and select **ADD**.
2. Select a task and choose **Complete** to mark it done.
3. Select a task and choose **Delete** to remove it.

Task data is stored in `tasks.txt` in the application's current working directory.
