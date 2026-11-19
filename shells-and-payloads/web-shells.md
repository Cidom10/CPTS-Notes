# Web Shells

A `web shell` is a browser-based shell session we can use to interact with the underlying operating system of a web server. Again, to gain remote code execution via web shell, we must first find a website or web application vulnerability that can give us file upload capabilities

## Laudanum

[Laudanum](https://github.com/jbarcia/Web-Shells/tree/master/laudanum) is a repository of ready-made files that can be used to inject onto a victim and receive back access via a reverse shell, run commands on the victim host right from the browser, and more. The repo includes injectable files for many different web application languages to include `asp, aspx, jsp, php,` and more. This is a staple to have on any pentest

The Laudanum files can be found in the `/usr/share/laudanum` directory. For most of the files within Laudanum, you can copy them as-is and place them where you need them on the victim to run. For specific files such as the shells, you must edit the file first to insert your `attacking` host IP address to ensure you can access the web shell or receive a callback in the instance that you use a reverse shell

### Laudanum Demonstration

```bash
cp /usr/share/laudanum/aspx/shell.aspx /home/tester/demo.aspx
```

Add your IP address to the `allowedIps` variable on line `59`. Make any other changes you wish.

It can be prudent to remove the ASCII art and comments from the file. These items in a payload are often signatured on and can alert the defenders/AV to what you are doing

<figure><img src="https://cdn.services-k8s.prod.aws.htb.systems/content/modules/115/laud-upload.png" alt=""><figcaption></figcaption></figure>

We are taking advantage of the Upload File at the bottom. If successful, it prints the path to where it was saved.

You can navigate to this address and access your web shell

<figure><img src="https://cdn.services-k8s.prod.aws.htb.systems/content/modules/115/laud-success.png" alt=""><figcaption></figcaption></figure>

## Antak Webshell

`Active Server Page Extended` (`ASPX`) is a file type/extension written for [Microsoft's ASP.NET Framework](https://docs.microsoft.com/en-us/aspnet/overview). On a web server running the ASP.NET framework, web form pages can be generated for users to input data. On the server side, the information will be converted into HTML.

Antak is a web shell built in ASP.Net included within the [Nishang project](https://github.com/samratashok/nishang). Nishang is an Offensive PowerShell toolset that can provide options for any portion of your pentest

Since we are focused on web applications for the moment, let's keep our eyes on `Antak`. Antak utilizes PowerShell to interact with the host

The Antak files can be found in the `/usr/share/nishang/Antak-WebShell` directory

### Antak Demonstration

```bash
cp /usr/share/nishang/Antak-WebShell/antak.aspx /home/administrator/Upload.aspx
```

Modify `line 14`, adding a user (green arrow) and password (orange arrow)

<figure><img src="https://cdn.services-k8s.prod.aws.htb.systems/content/modules/115/antak-changes.png" alt=""><figcaption></figcaption></figure>

Upload like Laudanum, and navigate to the file in the system

<figure><img src="https://cdn.services-k8s.prod.aws.htb.systems/content/modules/115/antak-creds-prompt.png" alt=""><figcaption></figcaption></figure>

Enter your credentials, and the shell will appear

<figure><img src="https://cdn.services-k8s.prod.aws.htb.systems/content/modules/115/antak-success.png" alt=""><figcaption></figcaption></figure>

## PHP Web Shells

According to a [recent survey](https://w3techs.com/technologies/details/pl-php) conducted by W3Techs, "PHP is used by `78.6%` of all websites whose server-side programming language we know".

We will be using [WhiteWinterWolf's PHP Web Shell](https://github.com/WhiteWinterWolf/wwwolf-php-webshell). We can download this or copy and paste the source code into a `.php` file

Attempting to do this initially will fail since rConfig is checking for the file type. It will only allow uploading image file types (.png,.jpg,.gif, etc.). However, we can bypass this utilizing `Burp Suite`.

