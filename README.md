<div align="center">

# ⌨️ LINUX DEV DECK
### <i>Produtividade DIY: De Sucata a Ferramenta de Desenvolvimento</i>

![Hardware](https://img.shields.io/badge/Hardware-MULTILASER_TC201-blue?style=for-the-badge&logo=intel)
![Software](https://img.shields.io/badge/Software-LUA_MACROS-orange?style=for-the-badge&logo=lua)
![OS](https://img.shields.io/badge/Host-WINDOWS_11-0078D6?style=for-the-badge&logo=windows)

![Status](https://img.shields.io/badge/Status-FINALIZADO-success?style=for-the-badge&logo=git)

<br>

<img src="assets/foto_final_zoom.jpg" alt="Dev Deck Final" width="335" style="border-radius: 8px; box-shadow: 0px 2px 8px rgba(0,0,0,0.5);">

<br>

<img src="assets/foto_final.jpg" alt="Dev Deck Final" width="685" style="border-radius: 10px; box-shadow: 0px 4px 10px rgba(0,0,0,0.5);">

##### <p>
  <b>O Problema:</b> Atalhos de teclado conflitantes entre Windows e VM Linux.<br>
  <b>A Solução:</b> Um teclado numérico isolado, remapeado via Lua, executando scripts de terminal e Git com um toque.
</p>

</div>

---

## ⚡ Funcionalidades
Este projeto transforma um teclado de membrana antigo em um **Macro Pad dedicado** para controlar o Terminal Linux dentro do VirtualBox.

* 🤖 **Isolamento de Hardware:** O Windows reconhece o teclado secundário e não digita números, apenas executa macros.
* 🐧 **Comandos Linux:** `sudo`, `apt update`, `ls -la` em um clique.
* 🐙 **Git Flow:** Ciclo completo de `add` > `commit` > `push` automatizado.
* 🪟 **Window Management:** Fechar janelas e girar a tela (atalho de pânico/fun).
* ⌨️ **Ergonomia:** Teclas `TAB`, `SPACE` e `BACKSPACE` posicionadas para digitação rápida de comandos.

---

## 🛠️ Layout & Mapeamento (v7.0)

<div align="center">

| 🏷️ Adesivo | ⌨️ Tecla Física | ⚙️ Função / Comando |
| :--- | :--- | :--- |
| **GIT PUSH** | `-` (Topo) | `git push` 🚀 |
| **TAB** | `+` (Meio) | `{TAB}` (Auto-complete) ↹ |
| **EXIT** | `.` (Ponto) | `Alt + F4` (Fechar Janela) ❌ |
| **ENTER** | `Enter` | `Enter` ↵ |
| **UPSIDE DOWN** | `NumLock` | `Ctrl+Alt+↓` (Girar Tela) 🙃 |
| **GIT ADD** | `/` (Barra) | `git add .` ➕ |
| **GIT COMMIT** | `*` (Asterisco) | `git commit -m ""` 💬 |
| **SPACE** | `0` (Ins) | `Space Bar` ␣ |
| **ERASE** | `,` (Del) | `Backspace` ⌫ |

</div>

---

<div align="center">

### 🐧 Comandos de Terminal (Numpad Central)

| Tecla | Função | Comando Bash |
| :---: | :--- | :--- |
| **7** | `COPY` | `Ctrl+Shift+C` |
| **8** | `PASTE` | `Ctrl+Shift+V` |
| **9** | `CLEAR` | `clear` |
| **4** | `SUDO` | `sudo ` |
| **5** | `UPDATE` | `sudo apt update` |
| **6** | `INSTALL` | `sudo apt install ` |
| **1** | `GO BACK` | `cd ..` |
| **2** | `HOME` | `cd ~` |
| **3** | `LIST` | `ls -la` |

---

## 🚀 Como Executar

### 1. Requisitos
* [LuaMacros](http://www.hidmacros.eu/forum/viewtopic.php?f=10&t=241) (Portable).
* VirtualBox instalado.

### 2. Configuração Crítica (VirtualBox)
> ⚠️ **IMPORTANTE:** Para que o script funcione dentro da VM, você deve impedir que o VirtualBox roube o teclado USB.

1.  No VirtualBox, vá em `Arquivo` > `Preferências` > `Entrada`.
2.  **DESMARQUE** a opção: `Capturar Teclado Automaticamente`.

### 3. Execução
1.  Conecte o teclado Multilaser.
2.  Abra o `LuaMacros.exe` como **Administrador**.
3.  Carregue o arquivo `linux_deck.lua`.
4.  Clique no botão ▶️ **Play**.

---

## 💻 O Código (Script Lua)

<details>
  <summary><b>👁️ Clique para ver o código completo (v7.0)</b></summary>
  <br>

```lua
-- INÍCIO DO SCRIPT DEV DECK V7.0 --
lmc_assign_keyboard('MACROPAD');
print('DevDeck v7.0 Iniciado');

lmc_set_handler('MACROPAD', function(button, direction)
  if (direction == 0) then return end 

  -- === COLUNA DIREITA ===
  if (button == 109) then lmc_send_keys('git push{ENTER}') -- GIT PUSH
  elseif (button == 107) then lmc_send_keys('{TAB}')       -- TAB
  elseif (button == 194 or button == 190) then lmc_send_keys('%{F4}') -- EXIT
  elseif (button == 13) then lmc_send_keys('{ENTER}')      -- ENTER

  -- === LINHA INFERIOR ===
  elseif (button == 96) then lmc_send_keys(' ')            -- SPACE
  elseif (button == 110) then lmc_send_keys('{BACKSPACE}') -- ERASE

  -- === BLOCO SUPERIOR ===
  elseif (button == 144) then lmc_send_keys('^%{DOWN}')    -- UPSIDE DOWN
  elseif (button == 111) then lmc_send_keys('git add .{ENTER}') -- GIT ADD
  elseif (button == 106) then lmc_send_keys('git commit -m ""{LEFT}') -- GIT COMMIT

  -- === BLOCO NUMÉRICO ===
  elseif (button == 103) then lmc_send_keys('^+c')         -- COPY
  elseif (button == 104) then lmc_send_keys('^+v')         -- PASTE
  elseif (button == 105) then lmc_send_keys('clear{ENTER}')-- CLEAR
  elseif (button == 100) then lmc_send_keys('sudo ')       -- SUDO
  elseif (button == 101) then lmc_send_keys('sudo apt update{ENTER}') -- UPDATE
  elseif (button == 102) then lmc_send_keys('sudo apt install ') -- INSTALL
  elseif (button == 97) then lmc_send_keys('cd ..{ENTER}') -- GO BACK
  elseif (button == 98) then lmc_send_keys('cd ~{ENTER}')  -- HOME
  elseif (button == 99) then lmc_send_keys('ls -la{ENTER}')-- LIST

  -- === SETAS ===
  elseif (button == 38) then lmc_send_keys('{UP}')
  elseif (button == 40) then lmc_send_keys('{DOWN}')
  elseif (button == 37) then lmc_send_keys('{LEFT}')
  elseif (button == 39) then lmc_send_keys('{RIGHT}')
  end
end)

```


</details>

<div align="center"> <sub>Desenvolvido com ♻️ Sucata por Gustavo Correa Campana em 2025</sub> </div>

