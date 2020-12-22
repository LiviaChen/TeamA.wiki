Git 流程簡易版：(from Chris)

使用 git bash

git clone https://gitxxxx 後面接你自己名字好知道是誰的

已經clone下來remote -v就有資料了

git pull 或push後面的origin master可以不用打

1.git pull

2.coding......

3.git status 隨時檢查狀態

4.git add . 或git add 檔名

5.git commit -m “message ”越清楚越好不用怕太長

有這指令可以優化git log —one line —graph —all 

6.git push

最後

以上指令都要 cd 到git clone 你自己名字的資料夾中進行


整個流程就是

我clone TeamAAA 下來取名Chris

使用前先檢查status 有無更新或忘記上傳

修改完檔案記得add 再commit 最後push 

git status > pull > add > commit > push 一直循環♻️

只要會這五個指令 其他碰到再去查詢


***


Git指令：(from Chris)

git —version

set

git config —global user.email “email”

git config —global user.name”name”


git init (初始化)

git status (檢視狀態)

git add . 或git add ［filename] (新增檔案)

git commit -m “[message]” （檔案變更）


git branch (查看分支)

git branch [name](新增分支）

git branch -d [name] (刪除分支)

git branch -d [name] (強制刪除分支)

git checkout [name] 切換

git checkout -b [name] 同時增加加切換


git push origin (分支)     上傳遠端分支

git push origin ：(分支) 刪除遠端分支


git merge [branch name]

git merge [branch name] —no-ff

git mergetool 


git log 查看檔案版本訊息

git log —one line —graph —all 


git remote -v 查詢repository

git remote add (origin) (html)


push 第一次要輸入帳密

git push -u (origin) (master or main)（上傳）


下載檔案

git clone (html) [filename]


git pull  (origin) (master)（更新專案）

git fetch


---
title: git basic (from 丁大哥)
---

## 基本觀念
<div style='text-align:center'>
<img style='width:90%; box-shadow:4px 4px 8px; padding:12px 12px 0 0' src="https://pic.pimg.tw/magicjackting/1608210551-2641447824-g.png" title="git concept.png" alt="git concept.png" />
<p style='margin-top:0.5em'>git 工作區, 整備區, 版本倉關係圖</p>
</div>

## Tools
* command line:  
    git (or `git for windows`)
* GUI:
    git-gui.exe, Tortoisegit, sourceTree, ...

## 基本操作
1. 從遠端複製到本地
    ```bash
    git clone https://github.com/magicjackting/abc.git
    ```

2. 將修改過的檔案 (或者新的檔案) 加入 git 的 `整備區` (stage area)
    ```bash
    git add file_A file_B
    # or
    git add *
    # or
    git add .
    ```

3. 將 `整備區` 內的東西**轉成正式 commit**.
    ```bash
    # 帶出文字編輯軟體, 寫註解.
    git commit
    # 直接寫註解
    git commit -m "your comments"
    # 很多行也可以
    git commit -m "your comments 
    for this commit"
    ```
    :::info
    * commit message 最好是盡可能的詳細 (它是寫給**日後的自己**看的, 千萬不要挑戰你自己的記憶力會有多好.)
    * 由於 commit message 可能都很長, 沒有把握的話最好是先把 commit message 先寫好, 再進行 commit.
    :::
4. 開分支
    ```bash
    git branch br_name
    ```

5. 切換到分支工作
    ```bash
    git checkout br_name
    ```

6. 主幹合併分支 (不是分支合併到主幹)
    ```git
    git checkout '主幹'
    git merge '分支'
    ```

## 和遠端同步
**遠端不一定要在別的電腦上.**
1. 先將遠端的異動抄回來
    ```bash
    git fetch
    ```

2. 遠端沒有異動,  
    直接將我們的異動推送到遠端
    ```bash
    git push
    ```

3. 遠端有異動  
    試行併版 (也可使用其他工具直接比對, 如: Tortoisegit, SourceTree, Beyond Comppare 4...)
    ```bash
    git merge --no-commit origin/master
    ```

    * 可以順利完成併版  
        將自己和遠端的異動合併
        ```bash
        # git merge 也可以 (因為已經完成 fetch 了)
        git pull
        # 完成後, 將我們的異動推送到遠端
        git push
        ```

    * 無法自動完成併版, 當下沒有時間進行併版:  
        **將自己的這一份改為其他分支再上傳**.
        ```bash
        git checkout -b <新分支>
        # 強制將 master 改回共同的那一個
        git brabch -f master <最後一個共同_commit>
        git push -u origin <新分支>
        ```

## 新增遠端
* 我們可以先建 本地 repo, 再設定遠端 repo 是 github.
    ```bash
    git init .
    ```
    東西都準備好了之後, 再設定遠端為 github.
    ```bash
    git remote add origin https://github.com/magicjackting/abc.git
    ```

* 每一個分支都需要設定它的 upstream. 因此新增分支時, 通常需要設定 upstream
    * 檢查分支的 upstream
        ```bash
        git branch -vv
        ```
        ```
        * dev    78e596c Fix bug of packet ...
          master 78e596c [origin/master] Fix bug of packet ...
        ```

    * upstream 可以 push 時順便設就好.
        ```bash
        git push --set-upstream origin master
        # or
        git push -u origin master
        ```
    * 或者是單獨設定某一個分支的 upstream  
      格式如下:
        ```bash
        git branch --set-upstream-to <remote>/<remote-branch> <locacl-branch>
        ```
        ```bash
        git branch --set-upstream-to origin/master master
        ```


***


(from 丁大哥)
* git for windows v2.22.0 以後的版本 (~v2.28.0??), 安裝的最後一個步驟可能出現
  system config error. 這個是因為 miniconda 或者 anaconda 在移除時遺留了一個
  registry.
    [HKEY_CURRENT_USER\Software\Microsoft\Command Processor]
    "AutoRun"=hex(2):...
  刪掉這個 AutoRun entry 就可以了.
  ** v2.29 應該己經修復這個 bug 了.

[git 設定]
   git 設定有三個大區塊 (同一個設定可以依需求設定在其中一個或多個區塊中)
   A. 版本倉 target Repo (.git/config)
      $ git config <config_name> ...
   B. 個人 Personal global (~/.gitconfig, $XDG_CONFIG_HOME/git/config )
      $ git config --global <config_name> ...
   C. 系統 System-wide (/etc/gitconfig)
      $ git config --system <config_name> ...
   Note: git4windows put some system-wide settings in C:\ProgramData\Git\config
         instead of /etc/gitconfig in minGW. It will be overrided by /etc/gitconfig.

   D. 優先次序 (數字小的先套用, 故權重低)
      1. 系統 system
      2. 個人 Personal (2nd settings, XDG)
      3. 個人 Personal
      4. 版本倉 Repository
   E. 顯示 git 的設定來源
      $ git config --list --show-origin
   F. 取消設定
      $ git config          --unset <config_name>
      $ git config --system --unset <config_name>
      $ git config --global --unset <config_name>


   G. Git 初始必設
      0. 初次安裝 git 必設:
       * your name
       * your email
       * 預設編輯器 Editor
       * 換行格式 (MAC, Linux, Windows)

   ex.
      $ git config --global user.name  "MagicJackting"
      $ git config --global user.email "jackting@hotmail.com"

      # 使用 VS Code 作為預設編輯器
      $ git config --global core.editor "code --wait"
      # 使用 VS Code 作為預設比較器
      $ git config --global diff.tool vscode
      $ git config --global difftool.vscode.cmd "code --wait --diff $LOCAL $REMOTE"

      # 呼叫 difftool 設定的程式來處理 diff
      $ git difftool
      # 使用編輯器修改 global 設定
      $ git config --global -e

      # Windows
      $ git config --global core.autocrlf true
      # macOS/Linux
      $ git config --global core.autocrlf input

      I. 中文(簡繁)系統必設:
       * git bash 設定:
         ** 將 Text -->> Font 改為 Yahei Mono, 及適當大小 (14 pt)
         ** 將 Text -->> Local 改為 C, Character set 改為 UTF8
            新版本不必修改也可以, 即維持原先的空白 (或者選 Default) 即可.
       * 系統設定:
         $ git config --system core.quotepath false

     II. 中文(簡繁)系統可能需要的設定:
         $ git config --system i18n.commit.encoding utf-8    # 提交信息的編碼
         $ git config --system i18n.logoutputencoding utf-8  # log 的編碼
         $ git config --system gui.encoding utf-8            # 圖形界面的編碼

   H. TortoiseGit 初始必設
      I. General ==>> Dialogs 1 --> Font for log messages
       * 改用 'Microsoft YaHei Mono' '12' pt
       * log 欄可以使用 Ctrl + 滑鼠的滾動軸 改變動態字體大小, 但點選不同的
         commit 時, log 欄的字體又會回到這個預設值.
       * 設定使用英文字型時, 中文使用系統預設的 '新細明體'
     II. Git ==>> User Info --> Name, Email (用戶名及電子信箱)
       * 目前的用途只是每次 commit 時會記錄這二個訊息
    III. TortoiseGit 的 "show log" GUI, 請記得
       * 顯示 "SAH-1" 及 "Commit Date"
       * 勾選左下方的 All branches 檢核框, 才能看到全部有命名的分支

     有安裝 BeyondCompare (4 或者 4 Pro) 時:
     IV. Diff Viewer ==>>
       * Configure the program used for comparing different reversions of files
         ** External
         ** "C:\Program Files\Beyond Compare 4\BComp.exe" %base %mine /title1=%bname /title2=%yname /leftreadonly
       * Configure viewer program for GNU diff files (patch files)
         ** External
         ** "C:\Program Files\Beyond Compare 4\BComp.exe" %base %mine /title1=%bname /title2=%yname /leftreadonly

     有安裝 BeyondCompare 4 Pro 時:
      V. Diff Viewer - Merge Tool ==>>
       * Configure the program used to resolve conflicted files
         ** External
         ** "C:\Program Files\Beyond Compare 4\BComp.exe" %mine %theirs %base %merged /title1=%yname /title2=%tname /title3=%bname /title4=%mname

     可以直接用系統 TortoiseGitMerge (建議修改顏色), TortoiseGitDiff (比較圖片用的), 或者改用免費的 WinMerge


[有關 git 的一些關念]
0. 關於 git for windows 的八掛:
   * git for windows 利用 minGW (Minimalist GNU for Windows) 及 MSYS2 來提供在
     windows 平台上執行 git 所需的 linux 環境.
   * minGW 則是在 CygWin 基礎上 (1.3.3版) 發展而來, 它是一個 C/C++ 編譯器套件,
     主要是用來跨平台編譯 windows 執行檔. 這些編譯出來的執行檔通常只須附加特定
     版本的 MSVC runtimes (一般 windows 平台上就附有這些 MSVC runtimes)
   * Cygwin 的起源非常早, 目的是在 Windows 平台上提供完整的標準 UNIX/POSIX 環境.
   * 早期 git for Windows 使用 MSYS (由 Cygwin 分支出來), 但是由於 MSYS 的作者
     並未專心於該專案, 以致大量落後於 Cygwin 的原代碼更新. 後來 git for windows
     小組決定脫離 MSYS, 自行重建及維護另一個類似的 MSYS 的環境因此有了 MSYS2.
     ** MSYS, MSYS2, Cygwin 都是提供 UNIX/POSIX 環境的套件.
     ** mingw64: 64-bit 原生 Windows software (使用 mingw-w64 x86_64 toolchain 編輯)
     ** mingw32: 32-bit 原生 Windows software (使用 mingw-w32 i686 toolchain 編輯)
     ** git for windows 和 MSYS2 所提供的 git 依然有些不同.
        最主要的是 git for windows 執行速度快了許多, 以及它和 windows 的整合度較好.
1. git 如何判別目前路徑是否受版本控制:
   * 檢查所有的上層路徑是否有 .git 子目錄
2. git 如何判別應該使用哪一個版本倉: (上層路徑中有多個 .git)
   * 使用上層路徑中 層數離目前路徑最近的 .git 子目錄
3. git bash 可以開啟多個 instance
4. git bash 會記錄最近輸入的指令
   * 向上鍵: 前一個指令
   * 向上鍵: 後一個指令
   * git bash 不會依前面輸入的部份指令自動過濾
5. 在 git bash 中輸入路徑/檔名時
   * 快速鍵 TAB (如果檔名或子目錄名已經可以辨認, 自動完成未輸入的部份)
   * 快速鍵 TAB TAB (檔名或子目錄名還不能完全分辨, 列出可能的部份)
6. git for windows 的檔案路徑
   A. 磁碟機代號, 路徑分隔
      C:\Users\a.txt      --> /c/Users/a.txt
      D:\Works\Proj_A     --> /d/Works/Proj_A/
   B. 路徑中有空白或特殊符號
      D:\Works\Proj ABC\  --> /d/Works/Proj\ ABC
7. git bash 下執行 windows 指令會產生亂碼, 是因為 git bash 被設定成使用 utf8 所致.
   這種情形下可以利用 winpty 來為 widnows 執行檔(只限 exe), 附加一個外殼, 就可以正常了.

   ref.
   https://github.com/git-for-windows/git/wiki/Install-inside-MSYS2-proper
   https://github.com/git-for-windows/git/wiki/Symbolic-Links


[git 指令]
0. 更新 git for windows (自己的) 版本
  A. $ git update-git-for-windows

1. 初始版本倉
   A. $ git init
   B. $ git init .
   C. $ git init <folder_name>
   D. 目錄中已經有檔案一樣可以建立初始版本倉

   E. 設定 '不用追蹤版本的檔案', 強列建議每個 Repository 都設.
      * 什麼東西不用追蹤版本?
        -1: 相依於 '被追蹤的檔案', 可以被重覆產生的檔案
            * 暫存/中繼檔
            * Compiler 產生的 .o, .lst, .xref...
            ex. 語法分析工具:
            * flex  可以將 .l 檔轉成 lex.yy.c
              --> 追蹤 .l 檔, 不必追蹤 lex.yy.c 檔
              bison 可以將 .y 檔轉成 y.tab.h, y.tab.c
              --> 追蹤 .y 檔, 不必追蹤 y.tab.h, y.tab.c 檔
        -2: security 相關的東西
            * 連接 DB 的 user/password
            * 私鑰 (個人的, 伺服器的, VPS的, DNS的...)

      * 作法: 新增一個 .gitignore 檔, 並把 .gitignore 檔加入 repository.
              檔內新增不用加入 repository 的 pattern 或檔名, 一行一個.
      * 樣版檔: https://github.com/github/gitignore
        例1: (python django)         例2: (uVision C/C++ project)
        ----------                   ----------
::      *.pyc                        lst/*
::      *.swp                        Obj_Rel/*
::      *.swo                        Obj_Dbg/*
::      __pycache__                  *.scvd
::      py3env                       *.uvguix.*
::      *.sqlite3                    *.bin
::      .DS_Store

      * 限制: git 無法 '簡單' 的處理 '必要' 但會依著 '專案裡的每個人' 或者 '每次使用'
              而有些許更動的檔案. 例如: uVision 的 <project>.uvprojx, <project>.uvoptx
        進階作法: 這幾個檔案 '暫時忽略異動', 有必要時再取消 '暫時忽略異動':
        $ git update-index    --assume-unchanged <path/to/file>
        $ git update-index --no-assume-unchanged <path/to/file>

   F. $ git init --bare <folder_name>
      server 用的版本倉 (沒有工作區)


2. git 基本觀念
             (local)工作區
  A.        working directory
              A         A |  (new or modified files)
   git        |    git  | |  git add
   reset HEAD |   reset | |
              |         | V
              |     (local)整備區
              |     Staging Area
              |           |
              +--------+  |  git commit
                       |  V
                 +-----------------+
                 |  (local)版本倉  |    ----------+
                 |   repository    |    <-------+ |
                 +-----------------+            | |
                        A |                     | |
             git  pull  | |                     | |
             git fetch  | |  git push           | |
                        | V                     | V
                   (remote)版本倉-1  ---->   (remote)版本倉-2
                     repository_1    <----     repository_2

  B. Staging Area 和 repository 位於 '工作目錄' 的 .git 子目錄中
     * Staging Area 又名 Index Area 又名 cache
     * 其實 Staging Area 就是 local repository 的一部份.
       你可想像 git add 時 file 都已經進到 repository 裡了, 但這些異動只是暫時被記錄下來,
       尚未正式登錄這些異動到目錄區.  等到 git commit 時, 目錄區才正式登錄這些異動.
     * 還有很重要的一點: git commit 之後 Staging Area 並不是空了, 而是和 HEAD 一致.

  C. .git 內容很大, 可能會比原始程式還大.
  D. 刪除 .git 整個版本歷史都會不見了.
  E. .git 也可以從別的同一來源版本倉的本地工作區 copy 過來

  F. bare repository 是沒有工作區的 repository, 通常作為 '遠端' 版本倉. 它的命名原則是 <xyz...>.git
     一般我們 clone 時, 會拿掉 '.git', 只留下 <xyz...> 當作工作目錄名稱.

  G. 分支 與 標籤
     * 所有末端節點應有名稱 (branch 分支 或者 tag 標籤), 否則即視為 '孤兒' 或 廢棄無用的節點.
       (在一般狀況下我們會找不到該節點: 因為 git 是由末端節點向 root 溯源)
       會產生孤兒的指令有:
       ** git commit --amend
       ** git rebase
       ** git branch --force 也可能會產生.
       ...
     * 分支與標籤的差異在: 分支會隨著新加的 Commit 而移動, 但標籤不會.
     * 以分支的名稱 Checkout 時, 分支和 HEAD 位置重合, 此時分支會隨著 Commit 移動.
       以分支的 hash code Checkout 時, HEAD 位置是指到 hash code 的 commit 上,
       而不是分支的名稱. 故此時分支並 '不會' 隨著 Commit 移動.
     * HEAD 指目前工作區所在的 commit 位置, 正常狀況下它會指到某個 '分支' 上.
       意即該分支和 HEAD 位置重合.
     * 所以分支代表的是某個節點位置, 而非的一般認為的由該節點一路往 root 回溯的所有節點.
       所以重點是 '分支停在哪', 而 '不是由哪開始'.

   H. 關於 commit_hash_code
      * git 的 commit_hash_code 為 SHA1 hash code (長度 160 bits), 和下列事項相關:
        ** 前一個 commit 的 hash code
        ** 本次 commit 的日期, 時間
        ** 修改的內容大小
        ** commit 的人員帳號
      * 使用 commit_hash_code 來指定 commit 時, 長度只須讓 git 可以找到唯一 commit 即可,
        不須指定全部 (一般 3~5 字碼即可, 不必 40 字碼全寫)
      * 一旦 commit 了, hash code 就會確定下來, 不會 (也不能) 改變.
      * 使用 git commit --amend 指令實際上是產生一個新的 commit 節點來替代原先的

   I. 關於 HEAD, ~ 及 ^
      * HEAD 指的是目前 checkout 的版本 (目前所在的 commit)
      * ~  為前一個 commit 節點
      * ~n 為前 n 個 commit 節點
      * ^  也是前一個 commit 節點
      * ^n 為和前一個 commit 節點同層的第 n 個 commit 節點 (因分支合併)
      * ~2 = ^^ = ^1^1 != ^2
        Ex.
      * HEAD^^  HEAD 的前二個 commit
      * AD2F~4  commit AD2F... 的前4個 commit


3. 複製版本倉到本地
   A. $ git clone <path_to_repository>
   B. $ git clone <path_to_repository> .
   C. $ git clone <path_to_repository> <local_folder>
   D. Example:
      1. $ git clone D:\repo\xyz.git
      2. $ git clone D:\repo\xyz.git wk_xyz
      3. $ md wk_xyz
         $ cd wk_xyz
         $ git clone D:\repo\xyz.git .
      4. $ git clone git://hv10002@192.168.10.1/volume1/repo/wx_hyzc.git
      5. $ git clone https://jack@bitbucket.com/path/to/git/repository/zxy.git .
      6. $ git clone ssh://hv10001@192.168.10.1/git_repo/wx_hyzc.git

   E. bare clone (複製成 bare repository)
      $ git clone --bare <path_to_.git> <folder_for_bare_repository>

   F. shallow clone (淺碟式複製)
      $ git clone --depth <depth> <path_to_repository>

   G. 淺碟式複製轉為完整
      $ git fetch --unshallow
      or
      $ git fetch --depth=1000000


4. 把檔案加入整備區
   A. 將檔案 (新增/變更) 加入整備區
      $ git add <file1> ...
   B. 將檔案的部份易動加入整備區 (互動式, 一段一段挑選)
      $ git add -p <file1> ...
   C. 後悔藥
      $ git reset
      or
      $ git reset HEAD -- <file_name>

      or
      也可以用以下指令, 它出現在檔案第一次用 git add 加到 repo 的指令回應中
      # 檔案留著, 但是不要在 staging area 的.
      $ git rm --cached <file_name>
      注意: 檔案 <file_name> 還沒有 commit 過, 才可以用這個指令.
            否則它會變成把 <file_name> 從 repo 中刪除 (commit 之後).
      它實際上是 stages the removal of the file(s) from the repo.

      狀況題:
      全新的 git 版本倉 (什麼版本都還沒有), get reset 可以用嗎? (ans: 可以)


5. git 狀態及檔案的異動
   A. 查詢 git 目前的狀態 (哪些檔案修改了, 整備區有些什麼, 未受管控的有哪些),
      $ git status

      # 精簡版 status
      $ git status -s

      # 可以用 git ls-files 查看 (已納入/未納入) 檔案列表. (ref 22.)
      $ git ls-files

   B. 比較 Working Area 和 cache (未執行 add 之前 cache := HEAD)
      註: 一但 git add 之後異動的部份 (Working Area 和 cache 之間) 就會不見了
      # 所有檔案的異動
      $ git diff

      # 單一檔案的異動
      $ git diff <file_name>

      # 多個檔案的異動
      $ git diff <folder or file_name_pattern>

   C. 比較 cache 和 HEAD
      $ git diff --cached <file_name>
      or
      $ git diff --staged <file_name>

   D. 比較 Woring Area 和 HEAD
      $ git diff HEAD <file_name>

   E. 比較 commit1 和 commit2
      $ git diff <commit1> <commit2> <file_name>

   F. 查看 repository 的修改歷史 (ref 18.)
      $ git log
      $ git log --all --graph --decorate --oneline
      $ git log --oneline --reverse
      # 最近十筆修改歷史
      $ git log -10

   G. 查看某一行的異動由何而來 (ref 20.)
      $ git blame <file_name>


6. 已經追踨版次的檔案之更名(或者搬家)及刪除
   A. 更名
      $ git mv <old_name> <new_name>

   注意: 不要更名 (搬家) 同時又更動檔案內容.
   * 這會被判定為 '刪了一個檔, 同時又新加了另一個檔'.
   * git 無法在同一個 commit 之下 '判定' 你即更動檔名, 又修改檔案內容.
     即便你先以 git mv 指令先更名 (搬家), 然後在未 commit 之前又 git add
     了你的內容更動.

   B. 刪除
      $ git rm <file_name>
   C. git mv 讓我們還可以追踨到該檔案未更名前的版本歷史,
      這是 svn 做不到的.


7. 把整備區簽入(checkin/commit) 到本地版本倉
   A. $ git commit
   B. $ git commit -m "messages..."
      輸入多行註解: 在未輸入未端的引號 '"' 之前, 可以自行換行.

   C. 後悔藥-1 (參考 14. 切換版本)
      $ git reset HEAD
      HEAD 請參考 2.G, 2.I

   D. 後悔藥-2 (補檔/刪檔或修正版本訊息)
      $ git add <additional_file>
      $ git rm  <add_by_mistake_file>
      ...
      $ git commit --amend

      * 指令 git commit --amend 更常用的型式是:
        再附加 --date=now 選項, 順便將 author date 一併修改為現在時間, 如:
      $ git commit --amend --date=now
      or
      $ git commit --amend --date=now --no-edit

   E. 訊息加注
      git commit 了之後, commit 的訊息是沒辦法直接改的.
      * 要改最後一個 commit 的訊息可以使用
        $ git commit --amend 直接修改

      * 但是要再往前改 commit 的訊息就要靠 git rebase 指令了.
        由於 git commit 的 hash 值計算包含了: 前一個 commit 的 hash 值, 提交的內容,
        提交的訊息 (log message), 提交的 時間...
        因此修改當中一個 commit 的訊息 (log message) 會使得它本身的 hash code 和原本的不同,
        進而使得整條 '版本鏈' 上後續的 commit 全部都必須重新計算 hash code.

      * 如果不是要大改, 只是要附加說明, 可以使用 git notes. 它不會更動原有的版本樹
        而是產生一個新的訊息節點附掛在原本的 commit 上, 只是在顯示訊息 (log message) 時, 將
        新增的訊息合併一起顯示出來.
      * 建議直接使用 tortoisegit 的 介面來附加 notes.

   F. commit 懶人招
      add 並 commit 版本倉已知的檔案
      $ git commit --all -m "messages..."
      or
      $ git commit  -am "messages..."
      * 注意: 請不要和 --amend 搞混了.

8. 新增遠端版本倉
   A. git clone 下來的工作區已經設有一個名為 origin 的遠端版本倉.
      使用 git init 開設的工作區則沒有此一設定, 須自行使用以下指令新增遠端版本倉
   B. 新增遠端版本倉
      $ git remote add <remote_name> <path/to/reomte/repository>
      ex. 自行新增遠端版本倉
      $ git remote add origin <path/to/reomte/repository>
   C. 移除遠端版本倉
      $ git remote remove <remote_name>
   D. 更名
      $ git remote rename <old_name> <new_name>
   E. 修改/更換遠端版本倉 '位置'
      I. 先 remove 掉原有的設定
     II. 再用原有的名稱重新 '加' 回去


9A. 設定 upstream (上游)
   註: 在 Git 裡, 每一個要上傳的分支都須要設定一個 upstream (上游),
       用以標示它所追踨的 "遠端" 分支.

   A. 檢查 upstream 設定
      $ git branch -vv
::    * dev    78e596c Fix bug of packet ...
::      master 78e596c [origin/master] Fix bug of packet ...

      -1. 目前分支為 dev, 且沒 upstream 設定
      -2. master 分支, 其 upstream 為 origin/master

   B. upstream 設定
      把目前分支上傳時可以順便設定 upstream
      $ git push --set-upstream <remote> <remote-branch>
      $ git push --set-upstream origin master
      or
      $ git push -u origin master

   C. 重新設定 upstream
      $ git branch --set-upstream-to <remote>/<remote-branch> <locacl-branch>
      注意: <remote>/<remote-branch> 必須是已知, 未曾 push 到 "遠端" 的 branch 無法設定.
            子目錄 "\.git\refs\remotes" 下有已知的每一個 remote repo 的每一個已知的 branch.

      ex1. 設定目前分支的 upstream
      $ git branch --set-upstream-to origin/master
      $ git branch -u origin/master

      ex2. 設定 dev 分支的 upstream
      $ git branch -u origin/master dev

   D. upstream 取消設定
      $ git branch --unset-upstream         (取消目前分支的 upstream 設定)
      $ git branch --unset-upstream master  (取消 master 分支的 upstream 設定)


9. 把遠端版本倉同步到本地版本倉
   註: 上傳之前通常要先確定 "遠端" 沒有新增 commit.
       即先執行 git fetch, 並確定 '遠端' 版本倉在我們上次 clone 或 push/pull 之後,
       沒有異動過. 若有異動, 需要用 git pull 或 git merge 進行合併.

   A. 下載遠端版本倉 (本地工作區不動)
      $ git fetch
   B. 下載遠端版本倉, 然後本地工作區 '進版' (HEAD 所在的分支移到相關的最新位置)
      $ git pull

      註: git pull 等同於:
          $ git fetch
          $ git merge

   C. 本地工作區有更動時 git pull 不一定能成功.
      (不論是工作區更動了但沒有 commit, 或者是本地版本倉和遠端版本倉各自有新的 commit.)
      不成功時的解決步驟:
      I. 使用 git stash [push] 將未 commit 的更動暫存起來
     II. git pull 成功後再 git stash pop 把暫存的更動重新套用到新版本的檔案上
    III. git pull 和 git stash pop 都可能會 merge 失敗, 解決沖突後即可 '繼續' 進行 merge.

    ex. 假設我們由 (B) 開始, 新增了 C, D 二個 commit
             +-- origin/master
             v
        A---(B)---C---D    master

      * push 之前, 我們先 fetch, 結果發現別人 push 了 E, F, G 三個 commit.
        如下:
              E---F---G    origin/master
             /
        A---(B)---C---D    master

      * 執行 pull 或者自行 merge 之後 (產生 H), 結果如下:
               E----F---G    origin/master
              /          \
        A---(B)---C---D--(H)  master

      * 這樣就可以成功的 push 回去了.


10. 把本地版本倉上傳到遠端版本倉
   註: 1. upstream 所指的 "遠端" 分支, 名稱不必和 "目前" 的分支名稱一致.
       2. 上傳時, 沒有必要把所有分支都往 '遠端' 版本倉送, 可以只處理一個分支.
       3. 除了目前使用中的 "分支名稱", 本地的 "分支名稱" 及 "標籤名稱" 並不會自動上傳至
          "遠端". 即便是在目前分支 "路上" (path) 的其他 "分支名稱" 也都不會.

   A. 把目前分支上傳到遠端, 順便設定 upstream
      註: upstream 沒設定時才會順便設定, 已經有設定時 upstream 不會被覆蓋.
      git push --set-upstream <remote> <remote-branch>

      ex. 把 master 分支上傳到 origin, 順便設定 upstream
      $ git push --set-upstream origin master
      or
      $ git push -u origin master

   B. 把目前分支上傳 (已經設定 upstream)
      $ git push

   C. 把目前分支上傳到遠端
      $ git push <remote> <local-branch>

      ex. 把目前分支上傳到 origin (遠端分支名稱 == 目前分支名稱)
      $ git push origin

      ex. 把目前分支上傳到 origin 上的同名分支 (遠端沒有該分支時建一個)
      $ git push origin HEAD

      ex. 把分支 devop 上傳到 origin 上的同名分支 (遠端沒有該分支時建一個)
      $ git push origin devop

   D. 所有分支上傳到遠端同名分支
      $ git push --all

   E. 把某分支上傳到 remote (只上傳不設定 upstream)
      git push <remote> <local-branch>:<remote-branch>
      git push <remote>/<remote-branch> <local-branch>

      ex. 把 master 分支上傳到 origin 的 master 分支
      $ git push origin/master master
      $ git push origin master:master
      $ git push origin master

      ex. push 本地 master 分支, 並指定遠端分支名稱為 devop
      $ git push origin master:devop

      ex. 移除移除遠端分支 devop
          push 本地 '空分支', 並指定遠端分支名稱為 devop (所以將之移除)
      $ git push origin :devop

   F. 上傳到另一個分支
      原始 origin 版序
      o---o---o---A---B  origin/master
      原始本地版序
      o---o---o---A---B  origin/master
               \
                X---Y---Z  dev

      $ git push origin +dev:master
      更動後版序
                A---B  (unnamed branch)
               /
      o---o---o---X---Y---Z  master


11. 暫存版本
   A. stash 支援堆棧操作. stash 堆棧中的版本, 不必要依次取出或套用.
   B. 把修改中的工作區暫存起來
      $ git stash
      or
      $ git stash push

   C. 列出 stash 堆棧
      $ git stash list
      stash@{0}
      stash@{1}
      stash@{2}

      顯示 stash 堆棧第n層 (stash@{n}) 的更動部份
      $ git stash show [-p <stash>]

   D. 把 stash 堆棧中最新(最近一次 push)的版本取回 (變動套用在現在的工作版本上)
      取回可能失敗 (因部份檔案內容沖突 (conflict), 須要手動解決沖突)
      $ git stash pop

      只套用更動, 不從堆棧中移除該 stash.
      $ git stash apply [<stash>]

   E. 清空整個 stash 堆棧
      $ git stash clear

   F. 直接移除 stash 堆棧中的異動, 不套用.
      $ git stash drop [<stash>]


12. 解決檔案內容沖突 (conflict)
    沖突發生時檔案內容會被插入 "<<<<<<<", "=======", ">>>>>>>" 等三種符號及前後的版本

::    If you have questions, please
::    <<<<<<< HEAD
::    open an issue
::    =======
::    ask your question in IRC.
::    >>>>>>> branch-a

    將沖突的部份修正 (將 二份 code 擇一或者改正, 並將三種符號刪去)
    即可將沖突的檔案加入 staging 或者自行下指令完成未完成的指令流程.

    註: tortoisegit 會產生三個暫時性的檔案, 他們同檔名但附檔名不一樣, 所以沖突修正好之後,
        必須使用 menu 操作設定檔案為 "resolved", 否則會一直被視為 conflict.


13. 開分支 branch
   注意: 一般而言 '分支' 所指的 commit 位置會依著後續的 commit 的提交而指向新 commit 的位置.

   A. 建立分支
      在目前位置
      $ git branch <branch_name>
      在特定版本上
      $ git branch <branch_name> <commits>
   Note:
      * 建立分支並不會順便切換分支
      * 在目前位置, 可以建立分支並順便切換, 請參考 14.C

   B. git 的分支是 0 成本的 (它只是個 ref 參考點), 這點和 svn 有很大的不同.
      svn 建立分支時會整原始程式拷貝一份.

   C. 強迫建立分支 (分支名已經存在了, 強迫改到指定位置上)
      $ git branch  -f     <branch_name> [<commits>]
      $ git branch --force <branch_name> [<commits>]

   D. 檢視分支名稱
      $ git branch
      or

      (list local)
      $ git branch --list
      $ git branch  -l

      (list remotes)
      $ git branch --remotes [--list]
      $ git branch  -r

      (list both)
      $ git branch --all
      $ git branch  -a

      $ git branch  -vv

   E. 更改分支名稱
      $ git branch -m <old_name> <new_name>
      $ git branch -c <old_name> <new_name>
      or (強迫更改)
      $ git branch -M <old_name> <new_name>
      $ git branch -C <old_name> <new_name>

   F. 刪除分支名稱
      $ git branch -d <old_name> <new_name>
      or (強迫刪除)
      $ git branch -D <old_name> <new_name>

      注意: 目前使用中的 branch, 可更名, 但無法刪除.

   G. 分支的運用
   一般分支的運用並沒有什麼限制, 可以自由發揮. 團隊開發中經常會對於分支有一定的規範:
   * 依人員建立的分支
   * 以主題為名 (增加某功能, 某個 bug 修復) 來建立的分支
   * 依 '測試', '釋出' 等不同階段來建立的分支
   * 也有混用的情形.
     一般團隊開發時, 我們會保持 master 為隨時可以編譯 '發佈' 的狀態 (即沒有開發中的功能或 bug,
     也沒有未完成測試的部份).
     再依 新功能, bug 修正... 開分支. 等這一些功能開發或錯誤修正都通過測試了再進行分支合併,
     之後進入 beta test, 之後再進入 pre-release, release 階段 (合併到 master).

     注意: 分支不一定要上傳至 remote 版本倉.
           上傳 (push) 時也應該檢查是否有將分支上的 commit 上傳 remote 版本倉.


14. 切換版本 (checkout)
   注意: 切換版本時, 工作區必須是 '未更動' 狀態. 有更動應儲存為 '新版本' 或 '暫存版本'
         或者 '放棄更動'
      1. 儲存為暫存版本: 參考 (11. 暫存版本)
      2. 放棄更動, 回到原本未修改的樣子
         $ git reset --hard  [HEAD]
         or
         $ git checkout <modified_files...>

   A. 切換版本 (有名字的)
      $ git checkout <tag_name>
      or
      $ git checkout <branch_name>

   B. 切換版本 (沒有名字的)
      $ git checkout <commit_hash_code>
      or
      $ git checkout <name>+('~' 或 '^' 及數字的組合)
      參考 (2.H 關於 commit_hash_code, 2.I 關於 HEAD, ~ 及 ^)

   C. 切換目前版本為新分支
      此一指令會保留所有異動, 因此檔案異動後, 才臨時決定要切換到新分支也行
      $ git checkout -b <new_branch_name>
      or
      $ git branch <new_branch_name>
      $ git checkout

   D. 切換為別的分支上的版本, 並建立新分支
      $ git checkout -b <new_branch_name> <source_branch_name>


15. 套用 commit (挑櫻桃)
   A. 套用其他分支上的某(幾)個 commit
      $ git cherry-pick <commit...>

   B. 套用可能失敗 (因部份檔案內容沖突 (conflict)), 需要手動解決沖突, (參考解決沖突的方法)
      也可以選擇放棄合併
      $ git cherry-pick --abort

   C. 如何挑櫻桃?
      以 GUI tool 查看版本樹, 並查看相關 commit 上的訊息.


16. 合併分支
   程式發展的觀點來說, 一旦分了支總會有需要合併的時候.
   A. 將指定的 branch 併入目前分支
      $ git merge <branch_name>

              A---B---C topic
             /
        D---E---F---G master

      $ git merge topic

              A---B---C topic
             /         \
        D---E---F---G---H master

   B. 合併可能失敗 (因部份檔案內容沖突 (conflict)), 需要手動解決沖突, (參考解決沖突的方法)
      也可以選擇放棄合併
      $ git merge --abort
   C. 產生正式合併結果之前, 可以 '試' 合併, 檢驗合併結果.
      $ git merge --no-commit


17. 打包壓縮 .git 及清掃垃圾
   A. 倒垃圾
      $ git gc

   B. 清除 reflog 中沒有參照的節點, 並重新打包壓縮
      $ git gc --prune=now
      or
      $ git gc --aggressive --prune=now
      打包壓縮時進行最佳化分析

   C. 深度清掃
   C1. 清除版本記錄 reflog (將現在時間之前的記錄由 reflog 中刪除)
       $ git reflog expire --expire=now --all
       or
       $ git reflog expire --expire-unreachable=now --rewrite --all
       重寫版本記錄

   C2. 清除 reflog 中沒有參照記錄的無用節點 (即版本樹上的 '孤兒' 節點)
       $ git prune
       or
       $ git prune --dry-run --verbose
       試運行, 不清掃垃圾

   Note: Git 預設會幫我們保存版本歷史記錄 90 天，如果這些記錄中已經有些 commit 物件不在分支線上，則預設會保留 30 天


18. 版本記錄
   A. 查看版本記錄
      $ git log
      $ git log --all --graph --decorate --oneline

      $ git log -10
      只列出最近十筆修改歷史

   B. 單行簡單版
      $ git log --oneline [--reverse]

   C. 取出 log 中的每一個 commit_hash_code
      $ git log | grep ^commit


19. 查看版本操作記錄
   $ git reflog

   Note:
   * log 裡記錄的是版本樹上的每一個有用的節點
   * reflog 則有我們的每一個操作記錄, reflog 屬於本地端資料, 不會 push 出去.


20. 查看檔案的修改歷程 (哪一行是誰在什麼時間點改的)
   $ git blame <file>

   Note: 這個最好是使用 GUI tool 看, 如 tortoisegit blame.


21. 檢查 git 版本倉的檔案系統
   $ git fsck [--unreachable] [--cache] [--no-reflogs]


22. 查看 (已納入/未納入) 版本管控的檔案列表
   # 查看已納入版本管控的檔案列表 (含路徑)
   $ git ls-files [<pattern>]

   # 列出 列在忽略名單中, 但被管控版本的檔案列表
   # 一般是用 git add -f 加入, 或者後來才加入 .gitignore 列表的
   $ git ls-files --ignored --exclude-standard

   # 列出 '未' 被管控版本的檔案列表
   $ git ls-files --others

   # 列出 列在忽略名單中, 且 '未' 被管控版本的檔案列表
   $ git ls-files --others --ignored --exclude-standard

   # 列出 '不' 在忽略名單中, 且 '未' 被管控版本的檔案列表
   $ git ls-files --others --exclude-standard


23. 新指令 git restore
   git-restore 是用於從尚未 commit 的更動中回復.

   A. 以 stage 區的內容來復原工作區
      $ git restore [--worktree] <file>

   B. 以 HEAD 的內容來復原 stage 區
      $ git restore --staged <file>

   C. 以 HEAD 的內容來復原 stage 區和工作區
      $ git restore [--source=HEAD] --worktree --staged <file>
      or
      $ git restore -SW <file>


[進階用法]
1. commits 合併, 修改, 插入, 刪除, 調動次序...
   $ git rebase -i <commit_hash>^
   註: git rebase 只能處理一直線的版本區段, 分支點及合併點都需要再進一步處理

   pick   := use commit
   reword := use commit, edit the commit log
   edit   := use commit, pause for amending
   squash := use commit, but meld into previous
   fixup  := like squash, discard this log message
   drop   := remote this commit
   ....

2. 利用 rebase, 修正 commit
   * 回復 commit 中刪過頭了的檔案
     $ git rebase -i <id of the commit that deleted the file>^
       # change pick to edit for that commit
     $ git checkout <id of the previous commit> <filename>
     $ git commit --amend
     $ git rebase --continue
   * 修正因前一次 rebase 而改變的 commit date
     $ git rebase --committer-date-is-author-date <id of the commit>^

   Note:
     git rebase 不會更動原本的 author date 但一定會改變 commit date.
     雖然如此, 我們還是可以在更動都完成之後再下一個
     $ git rebase --committer-date-is-author-date <commit_hash>^
     來把 commit date 再變回來

   * 互動式 git rebase (edit commit, 合併 commit, 刪除 commit, 插入 commit)
     $ git rebase -i  <commit_hash>^

   * 將目前的節點 (及向前的多個節點) 改掛到新位置之後
     (目前節點 向前數到 <old_branch_point> (不包含) 的所有節點, 重新放到 <new_branch_point> 之後)
     $ git rebase --onto=<new_branch_point> <old_branch_point>

3. git commit 日期及 author 日期作弊
   * 指定 (過去或未來) author date time
     $ git commit --date='2020/02/11 12:34:56'
   * 同時指定 author datetime 和 commit datetime
     $ GIT_AUTHOR_DATE='2020/02/11 12:34:56' GIT_COMMITTER_DATE='2020/02/11 12:34:56' git commit --date='2020/02/11 12:34:56'
     or
     $ GIT_COMMITTER_DATE='2020/02/11 12:34:56' git commit --date='2020/02/11 12:34:56'
     or
     $ GIT_COMMITTER_DATE="$(date)" git commit --date="$(date)"

   Note:
     * $() 是 bash 用來包裹 子命令的表示法.
     * --date="$(date)" 和 --date=now 相同, 是早期 --date 參數還不支援 'now' 時使用的寫法.
     * 不只 git commit 可以先指定 GIT_AUTHOR_DATE, GIT_COMMITTER_DATE
       像 git merge 雖沒有 --date 參數可用, 也可以用它們來改變簽入合併的日期和時間.
     * git commit         可以修改 commit date 和 author date
       git commit --amend 可以修改 commit date 但無法修改 author date.
       請改用以下指令
       $ git reset HEAD^
       $ git add ...
       $ git commit ...

4. 深度打掃版本倉 .git
   $ git fsck --unreachable --no-reflogs

   $ git reflog expire --expire-unreachable=now --all [--rewrite]
   $ git gc --aggressive --prune=now

5. git besect: Use binary search to find the commit that introduced a bug
   $ git bisect start
   $ git bisect bad                 # Current version is bad
   $ git bisect good v2.6.13-rc2    # v2.6.13-rc2 is known to be good
   $ git checkout <a-middle-commit>
   $ compile_and_testing ...
   $ git bisect bad
   $ git checkout <another-middle-commit>
   $ compile_and_testing ...
   $ git bisect good

   $ git bisect reset [<commit>]
   $ git bisect skip <commit> <commit>..<commit>

6. git submodule
7. git subtree

[Trouble Shooting]
1. when clone/pull/commit "fatal: early EOF fatal: index-pack failed"
   Method A. change config
  ::   [core]
  ::   packedGitLimit = 512m
  ::   packedGitWindowSize = 512m
  ::   [pack]
  ::   deltaCacheSize = 2047m
  ::   packSizeLimit = 2047m
  ::   windowMemory = 2047m

   Method B.
   ::  $ git config --global core.compression 0
   Method C.
   ::  $ git config --global core.compression 0
   ::  $ git clone --depth 1 <repo_url>
   ::  $ git fetch --unshallow
   ::  $ git pull --all

[good blogs]
1. git flow
   part1 - https://blog.hellojcc.tw/the-flaw-of-git-flow/
   part2 - https://blog.hellojcc.tw/a-better-git-flow/

2.
https://yodalee.blogspot.com/2017/03/git-patch.html
[使用 git patch 來搬移工作內容]
前幾天在改一個專案, 因為筆電的設備不夠強大, 只能到桌電上開發, 兩邊都是開發機,
也就沒有用 remote 的方式來同步專案. 今天, 要把那時候的 commit 搬回筆電, 只好使
用 git 的 patch 移動工作內容, 這裡記錄一下整體工作流程和解決衝突的方法.

首先是生成 patch, git 本身有兩種 patch 的功能, 一種是使用常見的 diff, 一種則是
 git 專屬的patch system. 常見的 diff 其實也就是git diff 生成的 patch, 內容就是:
這幾行刪掉, 這幾行加上去, 用 git diff > commit1.patch 就能輕鬆生成. git patch
system 則是用 git format-patch 來產生, 它提供比 diff 更豐富的資訊, 他的使用有幾
種方式:
$ git format-patch <commit>    從某一個 commit 開始往後生成patch
$ git format-patch -n <commit> 從某一個 commit 開始從前先成 n 個patch

使用 format-patch 的好處是, 它可以一次對大量的 commit 各產生一個 patch, 之後就能
用 git 把這些 commit 訊息原封不重放到另一個 repository 裡面；我自己的習慣, 是開
發一個 features 就開一個新的 branch, 這樣在生成 patch 的時候只要使用 format-patch
master, 就會把這條分枝的 commit 都做成 patch, git 會自動在檔案前綴 0001, 0002,
這樣用 wildcard patch 時就會自動排序好.
你說如果 patch 的數量超過10000 個怎麼辦……好問題, 我從來沒試過這麼多patch, 搞不好
我到目前為止的 commit 都沒這麼多呢, 一般 project 超過 10000 個 commit , 結果要用
patch system 來搬動工作內容也是滿悲劇的啦

細看 patch 的內容, 開頭是這個 commit 的概略訊息, 修改的檔案小結, 後面就是同樣的
 diff 內容.
::  From commit-hash Mon Sep 17 00:00:00 2001
::  From: author <email>
::  Date: Mon, 6 Mar 2017 14:07:42 +0800
::  Subject: [PATCH] fix getDates function
::
::  ---
::  database.py    | 9 +++++----
::  viewer.py      | 5 +++++
::  2 files changed, 10 insertions(+), 4 deletions(-)

現在我們來使用 patch, 把這些patch檔拿到要 apply 的 repository 裡
針對常見的 diff, 其實用 shell 的 patch 指令就能 apply 上去, 但它出問題的風險比較
高, 也不能把 commit 訊息帶上, 所以我都不用這招. 對 format-patch 產生的 patch, 我
們就能用 git apply 的指令來用這個 patch, 首先先用
$ git apply --check patch
來檢查 patch 能不能無縫補上, 只要打下去沒噴訊息就是正常.

接著就是用 git apply patch 把patch 補上, 然後記得自己commit 檔案.
這樣還是太慢, 我們可以用
$ git am *.patch
把所有的 patch 一口氣送上, 運氣好的話, 會看到一整排的 Applying: xxxxx, 所有的
commit 立即無縫接軌.

如果運氣不好, patch 有衝突的話, apply 就會什麼都不做.
衝突其實很常見, 只要你產生 patch 跟 apply patch 的地方有些許不同就會發生, 因為
patch 裡只記載了刪掉哪些內容、加上哪些內容, 一旦要刪掉的內容不同, apply 就會判
斷為衝突. 這跟 merge 的狀況不同, merge 的時候雙方有一個 base 作為基準點, 可以
顯示 <<<<<< ====== >>>>>> 的差異比較, apply 的資訊就少很多.
在 apply patch 的時候, 也可以使用 -3 來使用 3 方衍合, 但若你的 repository 中沒有
patch 的祖先, 這個 apply 一樣會失效.
衝突時 am 會跳出類似這樣的訊息:
::  Applying: <commit message>
::  error: xxxxxxxxxxxxxxxxxxx
::  Patch failed at 0001 <commit message>
::  The copy of the patch that failed is found in: .git/rebase-apply/patch
::  When you have resolved this problem, run "git am --continue".
::  If you prefer to skip this patch, run "git am --skip" instead.
::  To restore the original branch and stop patching, run "git am --abort".

這裡我們只能手動解決, 在 apply 的指令加上:
$ git apply --reject patch
這樣會補上那些沒有問題的 patch,  然後把無法補上的地方寫入 .rej 檔案中.
下一步我們要用編輯器, 打開原始檔跟 .rej 檔, 把檔案編輯成應該變成的樣子, 把該加的
檔案變化都 git add add 之後, 使用 git am --continue 完成 commit.
後悔了, 直接用 git am --abort 停掉 am 即可.

以上是 git patch system 的簡介, 我的心得是, 能用git remote 就用 git remote, merge
起來資訊豐富很多, 解決衝突也有 git-mergetool 如 vimdiff 可以用, 省得在那邊 format-patch
然後 apply 起來機機歪歪, 每個 commit 都要手動解衝突是會死人的.



可參考資料：
* Git 版本管理教學與 GitHub 雲端專案管理服務介紹 - 彭彭直播 at 2019/01/28：https://www.youtube.com/watch?v=NugoF40e6Dk
* 遠端多人合作開發－單分支：https://kingofamani.gitbooks.io/git-teach/content/chapter_5/pull.html