---
title: Đằng sau giao diện menu sexy của Persona! Triết lý thiết kế UI/UX của Atlus
date: 2026-12-04T10:10
category: design
tags:
  - ui
  - ux
  - persona
  - atlus
  - game-design
  - design
cover: /images/uploads/pasted-image-1796353978707.webp
excerpt: ''
draft: false
archived: false
---

Có một kiểu khen rất lạ mà gần như chỉ game của Atlus mới nhận được: người ta chụp màn hình… cái menu. Không phải boss, không phải cảnh cắt, mà là màn hình chọn đồ, chọn kỹ năng, bấm nút Pause. Persona 3 Reload ra mắt đầu năm 2024 và thứ lan truyền mạnh nhất trên mạng xã hội lại là menu tạm dừng, đến mức nhiều người gọi nó là "menu gợi cảm nhất lịch sử game".

Phần lớn game thường coi menu là lớp "vỏ" trung tính, càng vô hình càng tốt, thậm chí người ta còn phát minh ra tính năng ẩn HUD. Atlus thì khác, họ coi giao diện là một phần của nhân vật, của câu chuyện, của cảm xúc. 

Câu hỏi là: Họ làm vậy để làm gì? Nó có thật sự "tốt" về mặt UX không? Và tôi, với tư cách là 1 UXUI đang làm việc tại ngân hàng, học được gì từ đó.

## Không phải phép màu, mà là cách tổ chức đội ngũ

Trước khi bàn chuyện màu sắc hay font chữ, tôi nghĩ bí mật lớn nhất của Atlus nằm ở chỗ khác: họ đặt UI vào đâu trong bộ máy làm game.

Trong một cuộc phỏng vấn với Denfaminicogamer, đạo diễn Katsura Hashino (người đứng sau Persona 3, 4, 5 và Metaphor: ReFantazio) chỉ ra một thói quen của ngành game Nhật: UI thường được giao cho nhân viên mới, còn designer giỏi nhất thì đi vẽ nhân vật và bối cảnh. Ông thẳng thừng gọi đó là một sai lầm, và nói đó là lý do designer UI ở Atlus được trả lương cao. ([GamesRadar](https://www.gamesradar.com/persona-3-reloads-ui-goes-hard-and-one-indie-dev-reckons-theyve-figured-out-why))

Vài chi tiết đáng để ý:

- **Giữ người lâu năm.** Maki Hikizu, lead interface designer của Persona 3 Reload, từng làm UI cho Persona 5, Persona 5 Royal và Persona Q2. Kinh nghiệm được tích lũy qua từng dự án chứ không phải làm lại từ đầu.
- **Cả team cùng hiểu tầm quan trọng của UI.** Producer Ryota Niitsuma của P3 Reload kể rằng toàn bộ đội Persona làm việc với nhận thức chung về vai trò của giao diện. ([Automaton](https://automaton-media.com/en/news/20240207-26873/))
- **Dám trao quyền cho người mới có tư duy khác.** Koji Ise, lead UI của Metaphor, vào Atlus năm 2018 sau thời gian làm web trong ngành quảng cáo, và Metaphor là game đầu tiên anh thiết kế. ([GamesRadar](https://www.gamesradar.com/games/jrpg/the-lead-ui-designer-on-metaphor-refantazio-had-never-designed-for-a-game-before-he-just-rolled-up-and-made-some-of-the-best-ui-ive-ever-seen-in-a-jrpg))

Hashino cũng giải thích vì sao RPG cần đầu tư UI hơn thể loại khác: người chơi dành rất nhiều thời gian để chỉnh trang bị, đội hình, kỹ năng, tức là sống trong menu. Một khi bạn thừa nhận menu chiếm một phần lớn thời gian trải nghiệm, việc đầu tư vào nó trở thành chuyện hiển nhiên chứ không còn là xa xỉ.

## Mỗi game một ngôn ngữ, không có "design system chung"

Điều khiến tôi ngạc nhiên nhất: Atlus gần như không tái sử dụng phong cách giữa các game. Mỗi tựa có một màu chủ đạo và một ẩn dụ thị giác riêng, và ẩn dụ đó luôn bắt nguồn từ chủ đề của câu chuyện.

| Game | Màu chủ đạo | Ẩn dụ thị giác | Nó nói gì về câu chuyện |
| --- | --- | --- | --- |
| Persona 3 Reload (2024) | Xanh dương lạnh | Nước, bong bóng, mảnh kính; nhân vật chìm dần trong lòng nước | Cái chết, sự cô đơn, nội tâm nhân vật chính |
| Persona 4 (bản gốc) | Vàng tươi | TV, kênh truyền hình, không khí show tạp kỹ | Sự thật bị che đậy sau màn ảnh và truyền thông |
| Persona 5 Royal | Đỏ, đen, trắng | Pop-punk, chữ cắt dán kiểu thư tống tiền, góc cạnh sắc nhọn | Nổi loạn, chống lại trật tự xã hội |
| Metaphor: ReFantazio (2024) | Nhiều màu, chất vẽ tay | Tranh vẽ, chữ rune mã hóa từ Esperanto, nhân vật nằm dài ở menu chính | Giả tưởng phương Tây nhìn qua lăng kính Atlus |
| Persona 4 Revival (18/02/2027) | Xanh ngọc và vàng | Phản chiếu, nền tối, nhiều kiểu chữ nổi bật | Làm mới P4 nhưng giữ "gen" màu vàng cũ |

Ảnh chụp màn hình không nói hết được, vì một nửa cái hay nằm ở chuyển động. Bạn nên xem các menu này "chạy" trước khi đọc tiếp:

**Persona 3 Reload:** đi qua toàn bộ menu tạm dừng, để ý các lá bài lật và mặt nhân vật phản chiếu trên mảnh kính.

https://www.youtube.com/watch?v=4d6x1CIgLSc

**Persona 5 Royal:** menu chính, menu lệnh rồi đến giao diện chiến đấu. Video đặt Royal cạnh Persona 5 Strikers để so sánh, bạn cứ nhìn phần Royal.

https://www.youtube.com/watch?v=Jph48DYwBTo

**Metaphor: ReFantazio:** menu tạm dừng từ Skill, Item, Party đến Calendar, thấy rõ chất tranh vẽ và cách chuyển màn.

https://www.youtube.com/watch?v=L4ypdFi8zo8

**Persona 4 Revival:** trailer tính năng mới chính thức của Atlus, có lướt qua giao diện xanh ngọc và vàng.

https://www.youtube.com/watch?v=q6i8o3kkO9k

Với P3 Reload, art director Kumagai kể ý tưởng xuất phát từ màu xanh của bản gốc cùng hình ảnh nước chảy và bong bóng, lấy cảm hứng từ đảo Port Island và cả "biển trong tâm trí" của nhân vật chính. Team còn đi hỏi lại đội ngũ làm Persona 3 gốc và được biết họ vốn đã nghĩ đến nước chuyển động từ năm 2006. ([Automaton](https://automaton-media.com/en/news/20240207-26873/), [Megami Tensei Wiki](https://www.megatenwiki.com/wiki/Persona_3_Reload))

Với Metaphor, hành trình tìm phong cách không hề suôn sẻ. Koji Ise kể ở GDC 2025 rằng các bản nháp đầu tiên thử hướng hoài cổ thời NES, hướng giấy da cổ, rồi cả một hướng na ná Persona, nhưng đều bị loại vì thiếu bản sắc, quá tối hoặc quá rườm. Chỉ khi Hashino khuyên anh bớt nghe người khác và tập trung vào điều mình muốn, team mới chốt được kim chỉ nam "hyper stylish" với bốn trụ cột: ngầu, nhập tâm, gợi tò mò và đáng bàn tán. ([GamesRadar](https://www.gamesradar.com/games/jrpg/the-lead-ui-designer-on-metaphor-refantazio-had-never-designed-for-a-game-before-he-just-rolled-up-and-made-some-of-the-best-ui-ive-ever-seen-in-a-jrpg))

Tôi đặc biệt thích chi tiết P4 Revival: dù làm lại toàn bộ giao diện, Atlus vẫn giữ màu vàng làm "DNA", giống cách P3 Reload giữ màu xanh. ([GamesRadar](https://www.gamesradar.com/games/persona/atlus-youve-done-it-again-new-look-at-persona-4-revivals-stylish-menu-ui-confirms-a-complete-transformation-for-the-og-jrpg/))

## Bốn nguyên tắc làm nên "chất Atlus"

Gạt chuyện khen chê sang một bên, tôi rút ra được bốn nguyên tắc lặp lại ở hầu hết game của họ.

### UI là một phần của thế giới, không phải lớp phủ bên trên

Hầu hết game coi menu là "meta": bước ra khỏi thế giới game để xử lý số liệu. Team Metaphor nói rõ họ từ chối cách nghĩ đó và thiết kế UI như một sợi dây nối người chơi với thế giới. Thế nên bạn mở menu P3 Reload và thấy nhân vật chính chìm trong nước; mở menu Metaphor và thấy chàng trai nằm dài. Ngay cả lúc "tạm dừng", bạn vẫn ở trong câu chuyện.

### Mỗi màn hình là một thiết kế riêng

Theo Hashino, shop hay menu chính đều có một chương trình chạy riêng và một bản thiết kế riêng, và việc này ngốn rất nhiều thời gian. ([Kotaku](https://kotaku.com/metaphor-refantazio-persona-5-menu-ui-hashino-1851667088)) Đây là điều ngược hẳn với tư duy component tái sử dụng mà bọn tôi làm sản phẩm vẫn theo. Hệ quả: không màn nào trông như "một form điền sẵn".

Nếu bạn tò mò "bên dưới nắp capo" trông thế nào, video dưới đây dùng RenderDoc để tách từng lớp mà engine vẽ nên một màn menu Persona 5, bộ khung mà Royal giữ gần như nguyên vẹn. Xem xong bạn sẽ hiểu vì sao Hashino bảo mỗi màn là một "chương trình riêng".

https://www.youtube.com/watch?v=RtmAoMJ10V0

### Chuyển động là phản hồi, không chỉ là trang trí

Ở Metaphor, gần như mọi lần bấm nút đều kèm một hiệu ứng thị giác. ([PC Gamer](https://pcgamer.com/games/rpg/persona-and-metaphor-refantazios-ui-designer-is-open-to-accessibility-options-for-players-who-find-the-stylish-menus-overstimulating-that-is-something-we-understand-well-need-to-work-on-and-provide-in-the-future)) Đồng nghiệp của Hashino là Shigenori Soejima cũng nhấn mạnh UI của họ không chỉ đẹp mà còn phải vận hành tốt và "cảm giác tuyệt" khi dùng. Chuyển động nhanh, dứt khoát khiến thao tác lặp đi lặp lại (mở túi đồ lần thứ 500) vẫn sướng tay. ([GamesRadar](https://gamesradar.com/games/rpg/how-did-persona-5-persona-3-and-now-metaphor-refantazio-achieve-some-of-the-best-ui-in-jrpg-history-its-veteran-atlus-director-stresses-unity-and-support-for-dev-teams))

### Đơn sắc + tương phản cực đại để "gánh" sự hỗn loạn

Bố cục của Persona 5 Royal nghiêng ngả, chữ nhảy múa, nhưng bảng màu chỉ có đỏ, đen, trắng. P3 Reload cũng gói gọn trong các sắc độ xanh. Đây là mẹo tôi thấy đáng học nhất: khi bố cục đã "quậy", màu sắc phải kỷ luật. Tương phản sáng tối mạnh giúp mắt vẫn tìm ra lựa chọn đang được focus giữa một rừng chuyển động.

Đây cũng là lý do Masahiro Sakurai (cha đẻ Kirby và Smash Bros.) từng gọi UI của Persona 5, bản gốc trước khi có Royal, là giao diện game yêu thích nhất của ông trên kênh YouTube "Creating Games". ([Automaton](https://automaton-media.com/en/news/20240207-26873/))

## Mặt trái: đẹp không miễn phí

Nếu chỉ khen thì bài này sẽ thành bài PR. Ở góc nhìn UX, phong cách của Atlus có ba cái giá rõ ràng.

**Khả năng đọc.** Chính Hashino thừa nhận các bản menu đầu tiên khi làm Persona 5, nền móng của Royal sau này, "không thể đọc nổi", team đã phải tinh chỉnh rất nhiều lần mới đạt mức dùng được. ([GamesRadar](https://www.gamesradar.com/games/jrpg/persona-director-and-jrpg-veteran-says-the-amazing-menus-in-metaphor-refantazio-were-really-annoying-to-make-just-as-persona-5s-were-impossible-to-read-at-first)) Những góc nghiêng và chữ cắt dán mà ta thấy đẹp là kết quả của cả một quá trình "gọt" cho đến khi đọc được.

**Accessibility.** Một số người chơi Metaphor báo cáo cảm thấy buồn nôn, chóng mặt, khó chịu về thể chất trước các chi tiết và hạt chuyển động trong menu. Koji Ise thừa nhận vấn đề và nói sẽ cần làm chế độ tinh giản trong tương lai, nhưng giờ thì rất khó vì UI đã gắn chặt với cơ chế game. ([PC Gamer](https://pcgamer.com/games/rpg/persona-and-metaphor-refantazios-ui-designer-is-open-to-accessibility-options-for-players-who-find-the-stylish-menus-overstimulating-that-is-something-we-understand-well-need-to-work-on-and-provide-in-the-future)) Bài học kinh điển: accessibility phải được tính từ ngày đầu, vá vào sau thì đắt gấp bội.

**Chi phí sản xuất.** Hashino mô tả việc làm menu kiểu này là "thật sự phiền" và ngốn nhiều thời gian hơn dự tính. Mỗi màn một thiết kế riêng nghĩa là mỗi màn một lần code, một lần test, một lần sửa khi localize sang ngôn ngữ khác. Không phải studio nào cũng gánh nổi.

Ngoài ra còn một đánh đổi nhỏ: bản gốc Persona 3 có một chi tiết UI gắn lệnh chiến đấu với chủ đề cái chết, và Kotaku cho rằng P3 Reload đã đánh mất nó khi làm lại. ([Kotaku](https://kotaku.com/persona-3-reload-ui-loses-the-originals-best-feature-1851225937)) Đẹp hơn chưa chắc đã "có ý nghĩa" hơn.

## Bài học cho người làm sản phẩm

Bạn không cần làm app ngân hàng trông như Persona 5 Royal (và làm thế thì đội compliance sẽ gọi bạn lên phòng họp). Nhưng có vài điều tôi nghĩ mang về được:

| Atlus làm | Bản áp dụng cho app, web |
| --- | --- |
| UI có tiếng nói riêng, nối với câu chuyện | Xác định rõ cá tính thương hiệu và để nó thể hiện ở vài điểm chạm chọn lọc (onboarding, màn thành công, empty state) |
| Mỗi màn một thiết kế riêng | Giữ design system cho 90% màn hình, dành "ngân sách phá cách" cho vài màn người dùng nhớ nhất |
| Chuyển động làm phản hồi | Micro-interaction ngắn, có mục đích cho thao tác lặp lại; luôn tôn trọng cài đặt giảm chuyển động |
| Đơn sắc, tương phản cao | Bố cục càng mạnh thì bảng màu càng phải tiết chế |
| Đầu tư và giữ người làm UI | Đặt designer có kinh nghiệm nhất vào những luồng người dùng dành nhiều thời gian nhất |

Cái tôi thấy đáng học nhất ở Atlus không phải là một phong cách, mà là một thái độ: họ tôn trọng những màn hình mà người ta hay coi là "phụ". Trong bất kỳ sản phẩm nào, nơi người dùng dành nhiều thời gian nhất cũng là nơi xứng đáng được chăm chút nhất. Còn bạn thì sao, màn menu nào của Atlus khiến bạn phải bấm nút chụp màn hình?

## Nguồn tham khảo

- [Persona 3 Reload's UI goes hard – GamesRadar](https://www.gamesradar.com/persona-3-reloads-ui-goes-hard-and-one-indie-dev-reckons-theyve-figured-out-why)
- [Persona 3 Reload's viral "sexy UI" – Automaton](https://automaton-media.com/en/news/20240207-26873/)
- [Persona director says Metaphor menus were "really annoying" – GamesRadar](https://www.gamesradar.com/games/jrpg/persona-director-and-jrpg-veteran-says-the-amazing-menus-in-metaphor-refantazio-were-really-annoying-to-make-just-as-persona-5s-were-impossible-to-read-at-first)
- [Hashino on Metaphor's UI – Kotaku](https://kotaku.com/metaphor-refantazio-persona-5-menu-ui-hashino-1851667088)
- [How Atlus achieved some of the best UI in JRPG history – GamesRadar](https://gamesradar.com/games/rpg/how-did-persona-5-persona-3-and-now-metaphor-refantazio-achieve-some-of-the-best-ui-in-jrpg-history-its-veteran-atlus-director-stresses-unity-and-support-for-dev-teams)
- [Koji Ise at GDC 2025 – GamesRadar](https://www.gamesradar.com/games/jrpg/the-lead-ui-designer-on-metaphor-refantazio-had-never-designed-for-a-game-before-he-just-rolled-up-and-made-some-of-the-best-ui-ive-ever-seen-in-a-jrpg)
- [Accessibility và menu Metaphor – PC Gamer](https://pcgamer.com/games/rpg/persona-and-metaphor-refantazios-ui-designer-is-open-to-accessibility-options-for-players-who-find-the-stylish-menus-overstimulating-that-is-something-we-understand-well-need-to-work-on-and-provide-in-the-future)
- [Persona 4 Revival menu UI – GamesRadar](https://www.gamesradar.com/games/persona/atlus-youve-done-it-again-new-look-at-persona-4-revivals-stylish-menu-ui-confirms-a-complete-transformation-for-the-og-jrpg/)
- [Persona 3 Reload – Megami Tensei Wiki](https://www.megatenwiki.com/wiki/Persona_3_Reload)
- [P3 Reload UI loses the original's best feature – Kotaku](https://kotaku.com/persona-3-reload-ui-loses-the-originals-best-feature-1851225937)
