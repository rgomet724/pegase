@echo off
title Serveur PEGASE
cd /d %~dp0
echo Lancement de PEGASE...
echo.
echo Si Windows demande une autorisation pare-feu, acceptez.
echo.
node server.js
pause
