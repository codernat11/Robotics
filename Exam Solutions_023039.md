# **Ubuntu Linux Command Line & Git Exam — Solutions**

---

## **Section A — Basic Linux commands**

### **Q1**
```bash
pwd
```

### **Q2**
```bash
ls -la
```

### **Q3**
```bash
mkdir -p robot_ws/src/{navigation,localization} robot_ws/config robot_ws/logs
```

### **Q4**
```bash
touch main.cpp config.yaml README.md
```

### **Q5**
```bash
cp -r robot_ws backup
```

### **Q6**
```bash
mv config.yaml robot_config.yaml
```

### **Q7**
```bash
tail -n 20 system.log
```

### **Q8**
```bash
which python3
```

### **Q9**
* `cd /` : الانتقال إلى المجلد الجذر الأساسي للنظام (`root directory`).
* `cd ~` : الانتقال إلى مجلد المستخدم الحالي (`home directory`).
* `cd ..` : الانتقال خطوة واحدة للأعلى إلى المجلد الأب (`parent directory`).
* `cd -` : العودة إلى المجلد السابق الذي كنت فيه قبل آخر أمر `cd`.

### **Q10**
```bash
man chmod
```
*(أو لعرض ملخص سريع للاستخدام: `chmod --help`)*

---

## **Section B — Intermediate Linux commands**

### **Q11**
```bash
find ~ -type f -name "*.cpp"
```

### **Q12**
```bash
grep -rni "ERROR" --include="*.log" .
```

### **Q13**
```bash
grep -c "WARNING" robot.log
```

### **Q14**
* `echo "Robot started" > robot.log` : يكتب النص إلى الملف ويستبدل (يمسح) أي محتوى سابق موجود فيه (أو ينشئه إذا لم يكن موجوداً).
* `echo "Robot started" >> robot.log` : يلحق (`append`) النص في نهاية الملف دون حذف المحتوى السابق.

### **Q15**
```bash
python3 navigation.py > output.log 2> errors.log
```

### **Q18**
```bash
df -h && du -sh robot_ws
```

### **Q19**
* **الضغط:**
```bash
tar -czvf robot_backup.tar.gz robot_ws
```
* **فك الضغط:**
```bash
tar -xzvf robot_backup.tar.gz
```

### **Q20**
| Symbol | Purpose | Example |
| :--- | :--- | :--- |
| `\|` | تمرير مخرج أمر كمدخل لأمر آخر (`Pipe`) | `ps aux \| grep python` |
| `&&` | تنفيذ الأمر الثاني فقط إذا نجح الأول (`exit status 0`) | `mkdir test && cd test` |
| `\|\|` | تنفيذ الأمر الثاني فقط إذا فشل الأول (`non-zero exit`) | `cd build \|\| echo "Missing dir"` |
| `&` | تشغيل الأمر في الخلفية (`Background`) | `python3 server.py &` |
| `*` | بدل عام (`Wildcard`) يطابق أي سلسلة محارف (أو صفر محرف) | `rm *.tmp` |
| `$` | الإشارة إلى قيمة متغير (`Variable expansion`) أو نهاية سطر في regex | `echo $HOME` |

---

## **Section C — Advanced Linux commands**

### **Q21**
```bash
find /home -type f -size +500M 2>/dev/null
```

### **Q22**
```bash
awk -F',' '$2 == "active" && $3 > 70 {print $1}' robots.txt
```

### **Q25**
* **الرابط الذي سيبقى يعمل:** `hardlink.txt` سيبقى يعمل، بينما `symlink.txt` سيصبح رابطاً مكسوراً (`broken symlink`) يشير إلى ملف غير موجود.
* **السبب وعلاقة الروابط بالـ Inodes:**
  * كل ملف في Linux له `inode` يحتوي بياناته الوصفية (الصلاحيات، المالك، الحجم، مؤشرات كتل البيانات) ورقم `inode` فريد، بينما اسم الملف مجرد مدخل يربط اسماً برقم `inode`.
  * **Hard link** يشير مباشرة إلى نفس رقم الـ `inode` الأصلي؛ لذلك حذف اسم `original.txt` ينقص عدّاد الروابط (`link count`) فقط، وتبقى البيانات متاحة طالما بقي رابط صلب واحد على الأقل.
  * **Symbolic link** ملف خاص يخزن مساراً نصياً (`path`) يشير إلى `original.txt`؛ وعند حذف الهدف يصبح المسار بلا هدف.

### **Q26**
* **عنوان IP المحلي وواجهات الشبكة:**
```bash
ip a
```
* **الاتصال بمضيف بعيد:**
```bash
ping -c 4 <remote_ip_or_host>
```
* **جدول التوجيه:**
```bash
ip route show
```
* **منافذ TCP/UDP المفتوحة والمستمعِة:**
```bash
ss -tulnp
```

### **Q27**
* **عرض الملفات المطابقة أولاً:**
```bash
find ~/robot_ws/logs -type f -name "*.log" -mtime +7
```
* **حذفها في أمر مستقل:**
```bash
find ~/robot_ws/logs -type f -name "*.log" -mtime +7 -delete
```

### **Q28**
* **استهلاك CPU لكل عملية:**
```bash
ps -eo pid,ppid,cmd,%cpu --sort=-%cpu
```
* **استهلاك RAM لكل عملية:**
```bash
ps -eo pid,ppid,cmd,%mem,rss --sort=-%mem
```
* **الذاكرة المتاحة:**
```bash
free -h
```
* **استهلاك كرت الشاشة (NVIDIA):**
```bash
nvidia-smi
```
* **استخدام القرص:**
```bash
df -h
```
* **أعلى 5 عمليات استهلاكاً للذاكرة:**
```bash
ps aux --sort=-%mem | head -n 6
```

### **Q29**
```bash
#!/usr/bin/env bash

if [ -d "robot_ws" ]; then
  archive_name="robot_ws_backup_$(date +%F).tar.gz"
  tar -czvf "$archive_name" robot_ws
else
  echo "Error: Directory 'robot_ws' does not exist in $(pwd)." >&2
  exit 1
fi
```

### **Q30**
* **شرح مكونات الأمر:**
  * `ps aux` : يعرض جميع العمليات الجارية على النظام للمستخدمين كافة مع تفاصيلها (`a` كل العمليات المرتبطة بطرفية، `u` عرض المستخدم وتفاصيله، `x` تضمين العمليات غير المرتبطة بطرفية).
  * `sort -nrk 3` : يرتب المخرجات رقمياً (`-n`) تنازلياً (`-r`) بالاعتماد على العمود الثالث (`-k 3` وهو `%CPU`).
  * `head -n 5` : يأخذ أول 5 أسطر فقط من النتيجة المرتبة.
* **التعديل للترتيب حسب استهلاك الذاكرة (`%MEM` وهو العمود الرابع):**
```bash
ps aux | sort -nrk 4 | head -n 5
```

---

## **Section D — Linux permissions and ownership**

### **Q31**
* **القيم الرقمية:**
  * Owner (`rwx`): $4+2+1 = 7$
  * Group (`r-x`): $4+0+1 = 5$
  * Others (`---`): $0+0+0 = 0$
* **a. معنى كل صلاحية:**
  * `r` (قراءة): قراءة محتوى الملف.
  * `w` (كتابة): تعديل محتوى الملف.
  * `x` (تنفيذ): تشغيل الملف كبرنامج/سكربت.
* **b. هل يستطيع عضو في مجموعة `robotics` تعديل الملف؟** لا، لديه `r-x` فقط (لا يملك `w`).
* **c. هل يستطيع مستخدم خارج المجموعة تنفيذه؟** لا، صلاحيات الآخرين `---`.
* **d. التمثيل الرقمي:** `750`.

### **Q32**
| Numeric permission | Symbolic permission |
| :--- | :--- |
| `755` | `rwxr-xr-x` |
| `644` | `rw-r--r--` |
| `700` | `rwx------` |
| `640` | `rw-r-----` |
| `770` | `rwxrwx---` |
| `640` | `rw-r-----` |
| `555` | `r-xr-xr-x` |
| `600` | `rw-------` |

### **Q33**
* **a. بالصلاحيات الرقمية:**
```bash
chmod 754 controller.py
```
* **b. بالصلاحيات الرمزية:**
```bash
chmod u=rwx,g=rx,o=r controller.py
```

### **Q34**
* **a. إضافة صلاحية التنفيذ للمالك:**
```bash
chmod u+x file
```
* **b. إزالة صلاحية القراءة للآخرين:**
```bash
chmod o-r file
```
* **c. إضافة صلاحية الكتابة للمجموعة:**
```bash
chmod g+w file
```
* **d. الصلاحية الرقمية النهائية:** تبدأ من `644` (`rw-r--r--`) فتصبح `rwxrwxr--` أي **`774`**.

### **Q35**
* **a. تغيير المالك إلى `developer`:**
```bash
sudo chown developer robot_ws
```
* **b. تغيير المجموعة إلى `robotics`:**
```bash
sudo chgrp robotics robot_ws
```
* **c. تطبيق التغييرات بشكل متكرر (`recursive`):**
```bash
sudo chown -R developer:robotics robot_ws
```
* **d. إضافة `developer` إلى مجموعة `robotics` دون حذف مجموعاته الحالية:**
```bash
sudo usermod -aG robotics developer
```
* **e. التحقق من انتماء المستخدم للمجموعة:**
```bash
groups developer
```

### **Q36**
* **لماذا يحدث `Permission denied` رغم وجود `r`؟** لأن الدخول إلى مجلد (`cd`) أو اجتيازه للوصول إلى ملفات بداخله يتطلب صلاحية التنفيذ (`x`) على المجلد، بينما صلاحية القراءة (`r`) على المجلد تسمح فقط بقائمة أسماء محتوياته.
* **الفرق بين الملف العادي والمجلد:**
  * **الملف العادي:** `r` قراءة المحتوى، `w` تعديل المحتوى، `x` تشغيله كبرنامج.
  * **المجلد:** `r` عرض قائمة الأسماء داخله (`ls`)، `w` إنشاء/حذف/إعادة تسمية إدخالات داخله (يتطلب غالباً `x` أيضاً)، `x` الدخول إليه (`cd`) والوصول إلى بيانات وصفية/ملفات بداخله.

### **Q37**
```bash
find robot_ws -type d -exec chmod 755 {} +
find robot_ws -type f ! -name "*.sh" -exec chmod 644 {} +
find robot_ws -type f -name "*.sh" -exec chmod 755 {} +
```
* **لماذا `chmod -R 755 robot_ws` غير مناسب؟** لأنه سيجعل الملفات العادية غير القابلة للتنفيذ مثل ملفات المصدر `*.cpp` وملفات الإعدادات `params.yaml` قابلة للتنفيذ (`x`)، وهو يخالف المطلوب (`644`) ومبدأ تقليل الصلاحيات (`least privilege`).

### **Q38**
* **a. صلاحية `test.txt`:** `640` (`rw-r-----`) لأن القناع الافتراضي للملفات العادية هو `666` ($666 - 027 = 640$).
* **b. صلاحية `test_dir`:** `750` (`rwxr-x---`) لأن القناع الافتراضي للمجلدات هو `777` ($777 - 027 = 750$).
* **c. سبب الاختلاف:** نظام Linux يبدأ من قاعدة أساسية مختلفة؛ `777` للمجلدات (لأن `x` ضرورية للدخول) و`666` للملفات العادية (لعدم جعلها قابلة للتنفيذ تلقائياً)، ثم يطرح منها قيمة `umask`.
* **d. ضبط الصلاحيات الافتراضية ليكون الوصول للمالك فقط:**
```bash
umask 077
```

### **Q39**
| Permission | Numeric value | Purpose |
| :--- | :--- | :--- |
| **SUID** | `4000` | تشغيل الملف التنفيذي بصلاحيات مالك الملف (`owner`) بدلاً من صلاحيات المستخدم الذي شغّله |
| **SGID** | `2000` | على المجلدات: تجعل الملفات والمجلدات الجديدة ترث مجموعة المجلد؛ وعلى الملفات التنفيذية: تشغّلها بصلاحيات مجموعة الملف |
| **Sticky bit** | `1000` | على المجلدات المشتركة: تمنع المستخدمين من حذف أو إعادة تسمية ملفات يملكها غيرهم داخل المجلد حتى لو كان لديهم صلاحية كتابة على المجلد |

* **تفسير الصلاحيات:**
  * `-rwsr-xr-x` : ملف عادي مفعّل عليه `SUID` (`s` في خانة تنفيذ المالك).
  * `drwxrwsr-x` : مجلد مفعّل عليه `SGID` (`s` في خانة تنفيذ المجموعة).
  * `drwxrwxrwt` : مجلد مفعّل عليه `Sticky bit` (`t` في خانة تنفيذ الآخرين).
* **لماذا يُفعّل Sticky bit على `/tmp`؟** لأن `/tmp` قابل للكتابة من جميع المستخدمين، ومن دونه يمكن لأي مستخدم حذف أو تعديل ملفات مؤقتة يملكها مستخدمون آخرون.

### **Q40**
```bash
sudo groupadd -f robotics
sudo usermod -aG robotics ahmed
sudo usermod -aG robotics omar
sudo usermod -aG robotics sara

sudo mkdir -p /opt/robot_project
sudo chown -R :robotics /opt/robot_project
sudo chmod 2770 /opt/robot_project

# صلاحيات افتراضية للملفات والمجلدات الجديدة (ACL)
sudo setfacl -R -m g:robotics:rwx,o:--- /opt/robot_project
sudo setfacl -R -d -m g:robotics:rwx,o:--- /opt/robot_project
```

---

## **Section E — Git and real-world troubleshooting**

### **Q41**
* **Working directory:** مجلد العمل الفعلي على جهازك الذي تعدّل فيه الملفات (`git status` / `git diff`).
* **Staging area (Index):** منطقة تجهيز التعديلات التي ستدخل في الـ commit القادم (`git add <file>`).
* **Local repository:** قاعدة بيانات Git المحلية في مجلد `.git` التي تحفظ سجل الـ commits على جهازك (`git commit`).
* **Remote repository:** المستودع البعيد المستضاف على خادم مثل GitHub لمشاركة التعديلات مع الفريق (`git fetch` / `git pull` / `git push`).
* **نقل التعديلات من Working Directory إلى Remote:**
```bash
git add .
git commit -m "Update project files"
git push origin main
```

### **Q42**
* **a.**
```bash
git init
```
* **b.**
```bash
git config user.name "Your Name"
git config user.email "you@example.com"
```
* **c.**
```bash
git add .
```
* **d.**
```bash
git commit -m "Initial commit"
```
* **e.**
```bash
git branch -M main
```
* **f.**
```bash
git remote add origin <repository_url>
```
* **g.**
```bash
git push -u origin main
```

### **Q43**
```bash
git switch -c feature/localization
git add .
git commit -m "Add localization feature"
git push -u origin feature/localization

git switch main
git merge feature/localization
git branch -d feature/localization
```

### **Q44**
* **a. ما الذي حدث؟** تم تعديل نفس السطر بطرق مختلفة في فرعين مختلفين (`HEAD` والفرع المدمج `feature/navigation`) ولم يستطع Git دمجها تلقائياً.
* **b. ماذا يمثل `HEAD`؟** يمثل رأس الفرع الحالي الذي تدمج إليه (`main` عادةً).
* **c. حل التعارض بقيمة `1.5`:** عدّل الملف ليصبح `double max_speed = 1.5;` واحذف علامات `<<<<<<<`، `=======`، `>>>>>>>`.
* **d. الأوامر لإتمام الدمج:**
```bash
git add controller.cpp
git commit
```
* **e. إلغاء الدمج قبل إتمامه:**
```bash
git merge --abort
```

### **Q45**
* **تأثير الأوامر بشكل مستقل:**
  * `git reset --soft HEAD~1` : يحرك مؤشر الفرع للخلف commit واحداً، ويبقي التعديلات في **Staging Area** و**Working Directory**.
  * `git reset --mixed HEAD~1` (الافتراضي): يحرك الفرع للخلف commit واحداً، ويزيل التعديلات من **Staging Area** لكن يبقيها في **Working Directory**.
  * `git reset --hard HEAD~1` : يحرك الفرع للخلف commit واحداً ويمسح التعديلات من **Staging Area** و**Working Directory** نهائياً.
  * `git revert HEAD` : لا يحذف أي commit من التاريخ؛ بل ينشئ **commit جديداً** يعاكس تغييرات `HEAD` ويحفظ التاريخ سليماً.
* **الأفضل بعد دفع `commit D` إلى فرع مشترك:** `git revert HEAD`، لأنه يحافظ على سلامة التاريخ المشترك ولا يفرض على بقية أعضاء الفريق إعادة كتابة تاريخهم أو حل تعارضات مزامنة مزعجة.

### **Q46**
```bash
# 1. حفظ التعديلات والملفات غير المتتبعة مؤقتاً
git stash push -u -m "WIP on feature/slam"

# 2. الانتقال إلى main وإصلاح الخطأ
git switch main
# (تعديل ملفات الإصلاح...)
git add .
git commit -m "Fix critical bug on main"

# 3. العودة إلى فرع العمل واستعادة التعديلات
git switch feature/slam
git stash pop
```
* **الفرق بين `git stash apply` و`git stash pop`:**
  * `git stash apply` يطبّق التعديلات المحفوظة مع إبقاء نسخة منها في قائمة الـ stash.
  * `git stash pop` يطبّق التعديلات ثم يحذفها من قائمة الـ stash بعد نجاح التطبيق.

### **Q47**
* **Scenario A (`git merge feature` على `main`):** يُنشئ `merge commit` يجمع بين فرع `main` وفرع `feature` مع الحفاظ على مسار الفرعين.
  ```text
  A---B---C-------M (main)
       \         /
        D---E---F (feature)
  ```
* **Scenario B (`git rebase main` على `feature`):** ينقل commits الخاصّة بـ `feature` لتبدأ من أحدث commit في `main`، فينتج تاريخ خطي بـ commit hashes جديدة.
  ```text
  A---B---C (main)
           \
            D'---E'---F' (feature)
  ```
* **الذي يعيد كتابة التاريخ ولماذا يسبب مشاكل في فرع مشترك:** `git rebase` يعيد كتابة التاريخ (ينشئ commits جديدة بهويات مختلفة)؛ وعند تطبيقه على فرع مشترك يسبب تضارباً في السجل لدى زملائك الذين بنوا عملهم على الـ commits القديمة.

### **Q48**
* **a. الأسباب المحتملة لخطأ `403`:** انتهاء صلاحية Token/بيانات الدخول، تسجيل الدخول بحساب GitHub لا يملك صلاحية كتابة (`write`) على المستودع، أو إعدادات صلاحيات الفرع/المستودع.
* **b. الفرق بين Authentication وAuthorization:**
  * **Authentication (المصادقة):** التحقق من هويتك ("من أنت؟").
  * **Authorization (التفويض):** التحقق من صلاحياتك ("ما المسموح لك فعله مثل القراءة أو الكتابة؟").
* **c. التحقق من رابط الـ remote:**
```bash
git remote -v
```
* **d. هل يمكن استخدام كلمة مرور حساب GitHub عبر HTTPS؟** لا، GitHub أوقف استخدام كلمات مرور الحساب لعمليات Git عبر HTTPS ويعتمد PAT أو SSH.
* **e. ضبط المصادقة عبر PAT أو SSH:**
  * عبر PAT: أدخل الـ Personal Access Token مكان كلمة المرور عند المطالبة (أو ضمّنه في credential manager).
  * عبر SSH: ولّد مفتاحاً بـ `ssh-keygen -t ed25519`، أضف المفتاح العام إلى حسابك في GitHub، ثم غيّر رابط الـ remote إلى SSH عبر `git remote set-url origin git@github.com:company/robotics.git`.
* **f. هل المصادقة الناجحة تعطي تلقائياً صلاحية كتابة؟** لا، قد تكون هويتك صحيحة ولكن دورك في المستودع للقراءة فقط (`read`).
* **g. هل يحل `sudo git push` المشكلة؟** لا، لأن المشكلة تتعلق بصلاحيات الحساب والوصول إلى المستودع البعيد على GitHub، و`sudo` يغير صلاحيات المستخدم المحلي فقط وقد يسبب مشاكل ملكية لمفاتيح/ملفات Git.

### **Q49**
* **a. إيجاد hashes للـ commits المحذوفة:**
```bash
git reflog
```
* **b. استعادتها:**
```bash
git reset --hard <commit_hash>
```
*(أو إنشاء فرع جديد عندها: `git checkout -b recovered-branch <commit_hash>`)*
* **c. استعادة التعديلات غير الملتزم بها بعد `git reset --hard`:** غالباً لا يمكن استعادتها عبر Git لأنها لم تُحفظ كـ commit أو blob مرتبط، إلا عبر أدوات استعادة ملفات أو نسخ احتياطية/محررات.
* **d. الفرق بين `git log` و`git reflog`:**
  * `git log` يعرض سجل الـ commits الواصلة من الفرع الحالي.
  * `git reflog` يعرض سجل حركات `HEAD` والمراجع محلياً (بما في ذلك ما أُزيل بـ reset أو rebase) لفترة الاحتفاظ المحلية.

### **Q50**
1. **إصلاح ملكية وصلاحيات المجلد دون `chmod 777`:**
```bash
sudo chown -R "$USER:$USER" robot_ws
chmod 755 robot_ws
find robot_ws -type d -exec chmod 755 {} +
find robot_ws -type f -exec chmod 644 {} +
```
2. **جعل سكربت التشغيل قابلاً للتنفيذ:**
```bash
chmod +x scripts/start.sh
```
3. **مزامنة الفرع المحلي مع البعيد دون فقدان العمل:**
```bash
git fetch origin
git pull --rebase origin main
```
4. **منع تتبع `build/` و`install/` و`log/`:**
```bash
printf "build/\ninstall/\nlog/\n" >> .gitignore
```
5. **عمل commit للتغييرات المقصودة فقط:**
```bash
git add .gitignore config/params.yaml scripts/start.sh
git commit -m "Configure ignores, update params, and make start.sh executable"
```
6. **رفع التغييرات إلى المستودع البعيد:**
```bash
git push origin main
```
7. **لماذا يُعد استخدام `sudo` مع كل أمر أو `git push --force` على `main` ممارسة سيئة؟**
   * **الإفراط في `sudo`:** يعرض النظام لمخاطر أمان كبيرة إذا حدث خطأ في أمر أو سكربت، وقد يجعل ملفات داخل المشروع مملوكة لـ `root` فتظهر أخطاء صلاحيات لاحقاً للمستخدم العادي.
   * **`git push --force` على `main`:** قد يمسح commits دفعها أعضاء آخرون في الفريق ويكسر تاريخ الفرع الرئيسي المشترك.