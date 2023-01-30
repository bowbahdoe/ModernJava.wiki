# Overview

This tutorial shows how to download, setup and start the **ModernJava** project locally on your machine.

Alternatively, you can also work directly in the cloud, for free, and get started in just a few seconds. See:
* [[Editing Code in the cloud (codespaces)]]

## Prerequisites
* Your favorite text editor, e.g. [Vim](https://www.vim.org)
* [`git`](https://git-scm.com/downloads) installed (or any GUI or IDE plugin)

# Tutorial

## Download mdBook

Executable binaries are available for download on the [GitHub Releases page](https://github.com/rust-lang/mdBook/releases). Download the binary for your platform (Windows, macOS, or Linux) and extract the archive. The archive contains an `mdbook` executable which you can run to build your books.

To make it easier to run, put the path to the binary into your `PATH`.

Go to the [full guide](https://rust-lang.github.io/mdBook/guide/creating.html) to find other ways of downloading `mdbook`.

## Clone repository

To download the project, use the following command:
```
git clone https://github.com/Together-Java/ModernJava.git
```
You now have the project and all its data locally.

![image](https://user-images.githubusercontent.com/73871477/211923411-58ab9419-1645-4ee7-bf7d-2e2ca6058fbd.png)

## Run the project

Go into the downloaded directory
```
cd ModernJava
```

Then run this command to get the book hosted on localhost
```
mdbook serve --open
```
The book should be up and running now.

![image](https://user-images.githubusercontent.com/73871477/211924118-024e8679-6acc-40bb-b018-be57fe4bb8be.png)

Go to http://localhost:3000/ to access it.
