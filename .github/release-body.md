## 🎵 Zek Music

Player de músicas leve onde **cada pasta vira uma playlist**. Feito em Rust, para Linux e Windows.

### 📥 Baixar

| Sistema | Arquivo | Para quem |
|---|---|---|
| 🐧 Debian/Ubuntu/Mint | `zek-music_0.6.2_amd64.deb` | instala no sistema, com o "Abrir com" já configurado |
| 🐧 Fedora/openSUSE | `zek-music-0.6.2-1.x86_64.rpm` | instala no sistema, com o "Abrir com" já configurado |
| 🐧 Qualquer distro | `ZekMusic-x86_64.AppImage` | um arquivo só: `chmod +x` e execute |
| 🐧 Pendrive | `ZekMusic-Portatil-0.6.2-linux-x86_64.tar.gz` | portátil: guarda tudo na própria pasta |
| 🪟 Windows | `ZekMusic-Setup.exe` | instalador (recomendado): atalho no Menu Iniciar e desinstalador |
| 🪟 Windows | `ZekMusic-Windows-Portable-0.6.2.zip` | portátil: extraia e abra, sem instalar |

### ⚠️ Windows: aviso do SmartScreen
Como o programa ainda não tem assinatura digital paga, o Windows pode mostrar *"O Windows protegeu o computador"*.
Clique em **Mais informações → Executar assim mesmo**. O código é aberto e pode ser conferido neste repositório. (Também disponível na **Microsoft Store**.)

### 🐧 Linux — instalação manual

```bash
# .deb / .rpm
sudo apt install ./zek-music_0.6.2_amd64.deb
sudo dnf install ./zek-music-0.6.2-1.x86_64.rpm

# AppImage
chmod +x ZekMusic-x86_64.AppImage && ./ZekMusic-x86_64.AppImage

# portátil (tem um script para associar os arquivos de música)
tar xzf ZekMusic-Portatil-0.6.2-linux-x86_64.tar.gz && cd zek-music && ./instalar-associacoes.sh
```
No Fedora, se o AppImage reclamar de FUSE: `sudo dnf install fuse-libs`.

---

### ✨ O que há de novo na v0.6.2
- 🪟 **Controles na miniatura da barra de tarefas do Windows:** passe o mouse no ícone do Zek Music na barra de tarefas (mesmo minimizado) para usar os botões **Anterior**, **Tocar/Pausar** e **Próxima** em todas as versões (Portátil, Instalador e Microsoft Store)
- ⌨️ **Correção das teclas de mídia (`Fn` + Play/Pause, Anterior, Próxima) no Windows:** integração nativa com os controles de mídia do Windows (SMTC) e `WM_APPCOMMAND`, funcionando mesmo minimizado, pausado ou em segundo plano, além do painel de mídia do Windows 10/11
- 🏪 **Melhoria na versão Microsoft Store (MSIX):** detecção em tempo de compilação do build da Store e preservação da identidade `AppUserModelID` do pacote MSIX