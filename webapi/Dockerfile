FROM mcr.microsoft.com/dotnet/sdk:3.1
WORKDIR /app
COPY . .
RUN dotnet publish -c Release -o out
ENV ASPNETCORE_URLS=http://+:80
EXPOSE 80
CMD ["dotnet", "out/webapi.dll"]
