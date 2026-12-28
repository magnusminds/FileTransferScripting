# FileTransferScripting: upload a folder to multiple FTP servers in C#

A Windows Forms (.NET 8) tool that uploads a selected folder to several FTP servers in parallel, using [FluentFTP](https://github.com/robinrodricks/FluentFTP) and Serilog.

## Features

- Upload one folder to every configured server at the same time
- Optional ZIP compression before upload
- Overwrite with verify-and-retry for single-file uploads
- One log file per server under `logs/`

## How it works

```mermaid
flowchart LR
    UI[WinForms app] --> M[UploadManager]
    C[appsettings.json] --> UI
    M --> F[FluentFtpClientWrapper]
    F --> S1[FTP server 1]
    F --> S2[FTP server 2]
    F --> SN[FTP server N]
```

## Requirements

- Windows
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0) or later

## Configuration

Edit `FileTransfer/appsettings.json`. Add one entry per server:

```json
{
  "FtpSettings": {
    "Servers": [
      {
        "Name": "Server1",
        "FtpServer": "your-ftp-host",
        "FtpUsername": "your-username",
        "FtpPassword": "your-password",
        "FtpPort": 21,
        "FtpPath": "/upload/"
      }
    ]
  }
}
```

Do not commit real credentials.

## Run

```bash
dotnet run --project FileTransfer
```

Choose a folder with **Browse**, tick the compression box if you want a ZIP upload, then select **Share**.

## Limitations

- The completion message appears even if some uploads fail. Check the log files.
- Settings are read from the current working directory.
- This is a sample: passwords are stored in plain text in the settings file.

## About MagnusMinds

Built by [MagnusMinds IT Solution](https://github.com/magnusminds), a software engineering company working with .NET, Azure, AI and cloud technologies.

[.NET Core development services](https://www.magnusminds.net/dot-net-core-development-services-company) · [Case studies](https://www.magnusminds.net/case-studies) · [Contact us](https://www.magnusminds.net/contact-us)
