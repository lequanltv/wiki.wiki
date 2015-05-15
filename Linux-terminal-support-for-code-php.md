
**install deb linux**

> sudo dpkg -i cd /home/pc-mobiway/Desktop/opera-stable_29.0.1795.47_amd64.deb 

**apache2**

> sudo service apache2 start

> sudo service apache2 stop

**Search keywork in project**

> cd....  _tro den thu muc project_

> grep textsearch * -rin

Things to know when developing with VietEd

# **1. Basic Linux commands**
   - ENV bắt đầu bằng $ : $HOME, $PATH 
   - rm files (*) -rf (Recursive, Force)
   - ls -alh,
   - cd: cd $edx , 
         cd ../../../
         cd -
   -  mkdir -p
   - chmod 777 file, chmod 777 dir -R, 
       Ignore mode changes in git: `git config core.filemode false`
   - **grep & pipe**
      grep "vote_story_success" * -rin (recursive/case-Insensitive/line Number) | grep "js"

      grep 'icon' * -rin | grep phtml > log . After less log to view detail log file
   - less / zless (binary)
   - tail : tail -f logs/log.txt
   - Reverse command search (Search history): Ctrl + R
   - Find file: find . -name "regex" 
   - clear content file terminal: sudo vim ...  va :1,$d


   **Advanced**
   - ln -s src dest : Symlink
   - file file.txt : inspect a file type    

   **Shortcuts**
   - Terminal : New termnal : Ctrl + Shift + T, Close : Ctrl + Shift + W,  (tương tự Firefox)
   - Scroll Up trong 1 term: Shift + PageUp, 
   - Go to next terminal : Ctrl + Pageup/Down (Giống firefox)
   - off touchpad: sudo modprobe -r psmouse
   - on touchpad: sudo modprobe psmouse
   - Show time on bar: sudo apt-get install indicator-datetime
   
# **2. Basic Eclipse short cuts**

   - Giống Firefox:  Ctrl + W tắt file, Ctrl + PageUp/Down
   - Function/Methods Outline : Ctrl + O
   - Mở 1 file: (Copy từ dev info ấn chữ ` => file path => Ctrl C => togo eclipse : "Alt + F" => . => Ctrl + V
   - Go to last Edit : Ctrl + Q
   - Go to previous/next opened File : Alt + <-/->
   - Go to line #x : Ctrl + L
   - Delete current word : Ctrl+Shift+Backspace
   - When find more project `project ->properties->PhpInclude`


# **3. Github**

 - download code
	`git clone`
 - status
	`git status`
 - add
	`git add *
	git add path(modified)`
 - commit
	`git commit -a -m 'comment commit'
	git commit path(file need commit).`
 - pull	
	`git pull (download file server if modified server)`
 - push
	`git push (up to server)`

 - hot key
   B, N