# [Read in English](https://nvie.com/posts/a-successful-git-branching-model/) 

***
Bài viết được copy từ nhiều nguồn và chỉ mang tính chất tham khảo (Reference only)


# 1.Git branches
###  master
Đây là branch chính của tất cả các repository → code ở trên branch này là code đã ở trạng thái Production-ready.
Các developers không thể tự ý push code lên branch này, mà buộc phải thông qua Pull request từ cách branches khác.
Branch sẽ được tự động build và test qua hệ thống Travis-CI (CI/CD) → nếu build và test failed thì developers cần có trách nhiệm khắc phục càng sớm càng tốt.
Code trên branch master sẽ được release lên các server sit, uat, production, etc... qua cách đánh Tag tương ứng.
[Tìm hiểu thêm về sit, uat, production, etc...](https://www.gratasoftware.com/what-is-each-server-for-development-test-uat-or-staging-demo-and-production/)
###  develop
Đây là branch cho công việc phát triển code → code tại đây sẽ là xuất phát điểm cho tất cả các branch phát triển feature.
Code trên branch develop cũng sẽ được tự động build và test.
Các developers cũng nên hạn chế code trực tiếp trên branch develop nếu không cần thiết
###  feature
Feature branch là branch dành cho việc phát triển code cho cách tính năng / nhiệm vụ riêng biệt.
Branch cần được base từ Develop và merge lại vào Develop (tất cả các pull request để merge thẳng từ feature vào master sẽ bị reject).
Branch này sẽ không được tự động build và test, tuy nhiên developer khi pull request thì hệ thống sẽ build → nếu failed thì developer cần có nghĩa vụ phải fixed trước khi merge vào develop branch.
Cách đặt tên branch feature sẽ mặc định là: feature/ten_tinh_nang(EN) , feature/ten_nhiem_vu(EN)
###  hotfix
Khi một version đã được release lên môi trường sit / uat / production. Để fix các tính năng hoặc lỗi nhưng không muốn tiến hành một đợt release như workflow ở trên thì ta có thể mở ra những nhánh hotfix (có thể branch bắt đầu từ master). Nhánh này sau khi apply trên master sẽ bắt buộc cần phải merge vào nhánh develop. Cách đặt tên branch hotfix sẽ mặc định là: hotfix/ten_tinh_nang(EN) , hotfix/ten_nhiem_vu(EN)
###  release
Branch release là branch có thời gian tồn tại ngắn, được tách ra từ nhánh develop và để chuẩn bị cho việc release (ví dụ: thay version number).
Sau khi hoàn thành các thay đổi, branch sẽ được merge lại vào develop và master để tiến hành release (= cách đánh tag trên master). Branch này sau đó sẽ được remove ngay lập tức.
Tên branch release nên được đặt theo tên version, ví dụ: release-v1.0.0-beta1
###  pre-release
Đây là nhánh được tách ra từ develop trước khi tới nhánh release chính thức, có thể gọi là bản dùng thử trước [insider,demo,etc,..]

### stable
Phiên bản sản phẩm chạy ổn định nhất được tách từ master

***

# 2. Versioning
Cách đánh version trong dự án sẽ theo cách sau:
* Alpha version: áp dụng khi đang phát triển nội bộ (trong sprint, sit, uat). Ví dụ: version 1.0.0-alpha15_build_YYYYMMDD
* Beta version: áp dụng khi sản phẩm đã được đưa ra production nhưng vẫn được bên khách hàng dùng thử nghiệm
* Release version: áp dụng khi sản phẩm đã được đưa ra market (nhiều người biết đến, hoặc là sản phẩm thương mại) Version sẽ được đánh đồng nhất trên tất cả các platform (backend, frontend, ios, android). Version được release và version tên JIRA cần được map chính xác như nhau Khi apply hotfixes cho các version, chúng ta sẽ không bump version mà là đánh thêm số:
Ví dụ đối với version 1.0.0-alpha15_build_YYYYMMDD, khi apply hotfixes sẽ được tags dưới dạng 1.0.0-alpha15.1_build_YYYYMMDD , 1.0.0-alpha15.2_build_YYYYMMDD
* Stable version: Phiên bản ứng dụng chạy ổn định nhất được tách ra từ release, ví dụ sẽ được đánh version là 1.0.0-stable


***

# 3. Cách viết commit message trong git 
Có nhiều cách viết commit message, tùy vào mỗi dự án sẽ có mỗi cách viết khác nhau, cách hướng dẫn bên dưới đây chỉ mang tính chất THAM KHẢO, không phải là một quy chuẩn gì cả. 
### Tại sao cần một tiêu chuẩn chung về commit message
* Đội ngũ kĩ thuật đạt hiệu quả tối đa trong giao tiếp
* Giảm tối đa lỗi con người khi cùng làm việc chung trên một mã nguồn
* Lưu giữ đầy đủ thông tin có thể tìm kiếm và kiểm chứng được trong hệ thống
## Nguyên tắc viết commit message
Bắt đầu message title ngắn gọn nhằm tóm tắt được mục đích commit
> Ví dụ: CPS-123: Add shopping cart API
* Trong đó CPS là tên project trong hệ thống quản lý task, và 123 là id của task. (Thông thường sẽ được kết nối tới Jira, tham khảo: https://github.com/mongodb/mongo-tools) , `CPS-123` có thể là ID của task trên JIRA hoặc trên hệ thống quản lý task.
* Tiếp sau message title bằng một động từ ra lệnh mô tả hành động: Add, Drop, Fix, Refactor, Optimize, v.v…
### Các nguyên tắc để chuẩn hóa message title theo quy định
* Bắt đầu bằng chữ viết hoa
* Sử dụng tối đa 50 kí tự để mô tả commit message
* Không dùng dấu `.` để kết thúc
* Phân tách message tittle với message body bằng một dòng trắng
* Sử dụng message body để mô tả thông tin cụ thể hỗ trợ tìm kiếm lại. Nếu mô tả task trong hệ thống quản lý task đã đầy đủ và cụ thể thì chỉ ghi lại các thông tin quan trọng bằng keyword kèm nội dung như `(Importance: ..., References: ... , Supersedes: ..., Obsoletes: ..., See-Also: ..., v.v…)`
### Các động từ nên dùng trong message title
* Add = Thêm vào mã nguồn. Ví dụ: chức năng, test, thư viện
* Drop = Xóa khỏi mã nguồn. Ví dụ: chức năng, test, thư viện
* Fix = Sửa trong mã nguồn. Ví dụ: lỗi, typo
* Bump = Thay đổi version. Ví dụ: nâng phiên bản một thư viện đang sử dụng
* Make = Thay đổi công cụ hoặc quy trình build liên quan hạ tầng
* Refactor = Sửa đổi nhằm mục đích tái cấu trúc mã nguồn cũ. Ví dụ: Tách logic xử lý trong controller layer về business layer
* Optimize = Sửa đổi nhằm mục đích tối ưu hiệu năng cho mã nguồn cũ. Ví dụ: Tối ưu hiệu năng chức năng tìm kiếm đơn hàng bằng cách sử dụng thêm caching layer để giảm thời gian truy vấn từ cơ sở dữ liệu.
* Reformat = Sửa đổi nhằm mục đích định dạng lại code cũ. Ví dụ: xóa khoảng trắng, dòng trắng sai coding convention
* Rephrase = Sửa đổi liên quan tài liệu trong source code. Ví dụ comment trong source code (TODO / FIXME / …)
* Document = Sửa đổi liên quan đến tài liệu bên ngoài source code. Ví dụ thêm mô tả vào file README.md

### Git Commit Messages (Tham khảo thêm - Reference more)

* Use the present tense ("Add feature" not "Added feature")
* Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
* Limit the first line to 72 characters or less
* Reference issues and pull requests liberally after the first line
* When only changing documentation, include `[ci skip]` in the commit title
* Consider starting the commit message with an applicable emoji:
    * :art: `:art:` when improving the format/structure of the code
    * :racehorse: `:racehorse:` when improving performance
    * :non-potable_water: `:non-potable_water:` when plugging memory leaks
    * :memo: `:memo:` when writing docs
    * :penguin: `:penguin:` when fixing something on Linux
    * :apple: `:apple:` when fixing something on macOS
    * :checkered_flag: `:checkered_flag:` when fixing something on Windows
    * :bug: `:bug:` when fixing a bug
    * :fire: `:fire:` when removing code or files
    * :green_heart: `:green_heart:` when fixing the CI build
    * :white_check_mark: `:white_check_mark:` when adding tests
    * :lock: `:lock:` when dealing with security
    * :arrow_up: `:arrow_up:` when upgrading dependencies
    * :arrow_down: `:arrow_down:` when downgrading dependencies
    * :shirt: `:shirt:` when removing linter warnings
***
# 4. Nguyên Tắc Cơ Bản Khi Làm Việc Nhóm Với Git
### Luôn tạo branch mới
Luôn bắt đầu một task bằng một branch mới được tách từ một trong các branch chính được cập nhật mới nhất (master / develop / stable)
Tên của branch mới có thể sử dụng task id trong hệ thống quản lý task hoặc mô tả ngắn gọn (features/user_registration_api)
### Tuân thủ nguyên tắc đặt tên commit message
Chi tiết xem lại phần 3
### Commit / review sớm và thường xuyên
Nhằm giữ branch feature và branch chính gần nhau nhất có thể, việc này giúp:
* Cập nhật tình hình phát triển của dự án
* Giữ thành viên trong team luôn ở phiên bản mới nhất của branch chính
* Giảm xung đột khi tiến hành merge branch
### Mỗi commit chỉ thực hiện một nhiệm vụ
Rule này vô cùng quan trọng khi review / debug code. Thực hiện nhiều nhiệm vụ trong cùng một commit sẽ gây rất nhiều khó khăn cho các thành viên còn lại trong team để hiểu về commit đó.

> Ví dụ: Commit “CPS-123: Add shopping cart api “ có sửa đổi cả file template.html hay .gitignore là một commit không đúng chuẩn.

**Tip: Tuân thủ quy tắc đặt tên commit message với danh sách động từ (Add / Drop / Fix / Bump / Make / Refactor / Optimize / Reformat / Repharse / Document) là cách đơn giản để nhắc nhở bản thân luôn.**

### Không commit file không liên quan
Một trong các lỗi phổ biến nhất của lập trình viên là commit rất nhiều file không liên đến dự án. Ví dụ như file cấu hình được khởi tạo bởi IDE hay file test sinh ra trong quá trình lập trình chức năng.

Cách đơn giản để tránh lỗi này là apply `.gitignore` sớm ngay từ commit khởi tạo, trước đó cần review hết các IDE lập trình viên đang sử dụng để đưa thêm vào `.gitignore`.
***


# Source & Refer
* [DMG Team](https://github.com/dgmteam/wiki/wiki/Quy-t%E1%BA%AFc-s%E1%BB%AD-d%E1%BB%A5ng-c%C3%A1c-Branch-tr%C3%AAn-Git-v%C3%A0-c%C3%A1ch-%C4%91%C3%A1nh-version)
* [nvie.com](https://nvie.com/posts/a-successful-git-branching-model/)
* [Arerosuoghene Wisdom](https://medium.com/@itswisdomagain/git-101-introduction-to-git-for-newbies-bb14f6f9fc1)
* From Eway Engineering
 [1](https://medium.com/eway/git-101-c%C4%83n-b%E1%BA%A3n-v%E1%BB%81-git-dd0c71b359b5) [2](https://medium.com/eway/git-101-c%C3%A1ch-vi%E1%BA%BFt-commit-message-trong-git-d460c4e8697d) [3](https://medium.com/eway/git-101-5-nguy%C3%AAn-t%E1%BA%AFc-c%C6%A1-b%E1%BA%A3n-khi-l%C3%A0m-vi%E1%BB%87c-nh%C3%B3m-v%E1%BB%9Bi-git-90a2bdb2c6df) [4](https://medium.com/eway/git-101-p4-b%C3%AAn-trong-th%C6%B0-m%E1%BB%A5c-git-f7677d134256)
* [https://github.com/arslanbilal/git-cheat-sheet](https://github.com/arslanbilal/git-cheat-sheet)
* [https://github.com/git-tips/tips](https://github.com/git-tips/tips)
* [https://medium.com/dev-genius/git-101-everything-you-need-to-know-to-get-started-with-version-control-327e2a47af7b](https://medium.com/dev-genius/git-101-everything-you-need-to-know-to-get-started-with-version-control-327e2a47af7b)

***
## Thanks to

[![DS112](https://i.imgur.com/iXgnqXG.png)](https://github.com/3Tea)

### The article is for reference only
