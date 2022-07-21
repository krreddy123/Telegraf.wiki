## Expose Port

Expose 9273 telegraf port

FROM redis:nanoserver

EXPOSE 6378

COPY telegraf-install.ps1 C:\\tools\\

COPY telegraf.conf C:\\tools\\

RUN powershell.exe C:\\tools\\telegraf-install.ps1; \

                   echo "telegraf has been installed"
EXPOSE 9273
		

