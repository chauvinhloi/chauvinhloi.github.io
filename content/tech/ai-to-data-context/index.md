---
title: "Vì sao một lần nữa mình lại chuyển dịch từ AI sang Data, và lần này có gì khác?"
date: 2027-01-01
tags: ["AI", "Data", "Context", "Information Architecture", "Google Cloud"]
author: ["Châu Vĩnh Lợi"]
description: "Lý do mình quay trở lại với Data và Context trong bối cảnh AI Agent ngày càng phát triển."
summary: "Workflow và Agent đang dần ổn định, trong khi Context và Data lại trở thành những tầng quan trọng cần giải quyết."
cover:
  image: "four-layers-gen-ai.jpg"
  alt: "Bốn tầng của hệ thống Generative AI"
  relative: true
  hiddenInSingle: false
---

Công việc liên quan đến AI đầu tiên của mình là Data Scientist ở ngân hàng ANZ Úc. Sau khoảng một năm rưỡi, team cũng có một vài use case và model khá ổn để triển khai lên production, sẵn sàng phục vụ khách hàng.

Tuy nhiên, chắc các bạn cũng biết AI cần rất nhiều Data, rất nhiều. Mình đang nói đến con số vài terabyte, không phải chỉ một hai file CSV. Trong khi cả industry đang hào hứng với AI ở thời điểm đó, mình chuyển sang team Cloud Data Engineer đầu tiên của ANZ với một nhiệm vụ duy nhất: làm sao di chuyển và xử lý hàng trăm terabyte dữ liệu từ hệ thống legacy và core banking lên cloud để phục vụ cho các ứng dụng AI. Đó là câu chuyện của 7 năm trước.

Vài năm trở lại đây, sau khi thiết kế và triển khai khá nhiều giải pháp Generative AI cho doanh nghiệp lớn, mình nhận thấy tầng Workflow và Agent đang dần bão hòa.

Bão hòa ở đây có nghĩa là tech stack đang dần ổn định và không còn nhiều không gian để tối ưu theo hướng thực tiễn nữa. Model ngày càng mạnh hơn (Anthropic, OpenAI, Google, Open Weight, v.v.), Agent framework cũng đa dạng và hỗ trợ nhiều tính năng hơn (Agent Development Kit, LangChain, LangGraph,...), ngày càng nhiều giải pháp AI Workflow hơn.

Các doanh nghiệp mặt khác đang tập trung vào Integration, Operation, Governance và Security nhiều hơn. Mình dự đoán đây sẽ là mảng còn nhiều đất phát triển trong vài năm tới.

Một vấn đề cốt lõi mà mình luôn gặp phải trong toàn bộ các dự án AI vừa rồi lại nằm ở phần Context và Data. Agent cần Context và Context được xây dựng trên Data.

Như một câu nói kinh điển trong làng Data Science vài năm trước: **Garbage In, Garbage Out**. Đại khái nói rằng nếu dữ liệu đầu vào tệ thì kết quả đầu ra của model cũng sẽ tệ. Tương tự cho Agent, dữ liệu không đảm bảo sẽ dẫn đến Context sai lệch và Agent sẽ đưa ra quyết định không chính xác.

Cách tổ chức Data và kiểm soát Context layer lúc này lại trở nên vô cùng quan trọng. Mình sẽ đưa ra hai ví dụ sau để các bạn hình dung.

**Ví dụ 1: Context quan trọng**

Trong cuộc họp sáng thứ hai với các phòng ban khác nhau, bác CEO hỏi: *"How many active customers do we have today?"* CEO cần con số này cho cuộc họp với board trong tuần.

Bộ phận marketing và bộ phận product báo cáo hai con số hoàn toàn khác nhau. Cả phòng im bặt, hai con số chênh lệch quá nhiều mặc dù cả hai đều đúng.

Bộ phận marketing dùng dữ liệu telemetry từ ứng dụng (frontend) để báo cáo và quy định active customer là khách hàng có thực hiện giao dịch trong vòng 7 ngày trở lại. Trong khi đó, bên product dùng dữ liệu từ database (backend) và quy định active customer là khách hàng có thực hiện giao dịch trong vòng 30 ngày.

Như vậy, cùng một KPI nhưng mỗi bộ phận có cách tính khác nhau và nguồn dữ liệu cũng khác.

Nếu vấn đề này không được giải quyết trước khi triển khai AI Agent thì thông tin từ hệ thống Agent sẽ không đáng tin cậy cho dù prompt được thiết kế tốt đến cỡ nào.

Đó là lý do Context Layer vô cùng quan trọng, và trong ví dụ này, nó đóng vai trò chuẩn hóa KPI cho Agent.

**Ví dụ 2: Data quan trọng**

Trong lĩnh vực Medical Information có một khái niệm gọi là **Clinical Ambiguity** liên quan đến lịch sử khám bệnh, dùng thuốc, tiền sử gia đình và chẩn đoán loại trừ.

Chẳng hạn, bác sĩ ghi chú *"...loại trừ khả năng bệnh nhân mắc bệnh tiểu đường..."* hoặc *"...gia đình bệnh nhân có người mắc bệnh tiểu đường..."*. Khi Agent đọc thông tin này trực tiếp thông qua semantic retrieval (truy xuất thông tin dựa trên mức độ tương quan câu chữ), Agent có thể ngay lập tức kết luận *"bệnh nhân mắc bệnh tiểu đường"*.

Vấn đề này thực ra tồn tại từ trước khi có AI Agent do hệ thống thông tin y tế phải có cách lưu trữ để khi truy vấn bằng câu lệnh, người dùng có thể lọc ra trường hợp người bệnh thực sự mắc bệnh hay chỉ liên quan đến tiền sử bệnh án gia đình hoặc chẩn đoán loại trừ.

Như vậy, trước khi xây dựng ứng dụng AI Agent sử dụng dữ liệu y khoa, tầng Data bên dưới phải được tổ chức để giảm thiểu Clinical Ambiguity, làm tăng mức độ "tất định" (deterministic) và giảm rủi ro Agent suy đoán nhầm (hallucination).

Mô hình dữ liệu (Data Model) phải hỗ trợ việc tách bạch chẩn đoán cho người bệnh, tiền sử gia đình, lịch sử dùng thuốc và chẩn đoán loại trừ của bác sĩ. Các mô hình dữ liệu như HL7 FHIR và OpenEHR là những giải pháp phổ biến cho vấn đề này.

Đó là lý do Data Layer có tầm ảnh hưởng quyết định trong bối cảnh AI hiện nay, nhất là trong các lĩnh vực yêu cầu độ chính xác cao.

Hi vọng hai ví dụ trên giúp các bạn phần nào hiểu rõ tầm quan trọng của Context và Data.

Quay lại câu hỏi ban đầu: Vì sao một lần nữa mình lại chuyển dịch từ AI sang Data và Context?

Mặc dù tech stack cho Data cũng đã khá ổn định, các vấn đề kinh điển như tổ chức thông tin trong bối cảnh ứng dụng AI lại đòi hỏi sự dung hòa giữa ba khía cạnh: **Domain + Data + AI**

Bạn cần hiểu Domain để tổ chức Data và biết AI cần gì để xử lý Data cho phù hợp.

Hơn nữa, mức độ phức tạp cũng phụ thuộc vào khối lượng dữ liệu của hệ thống. Chẳng hạn, khi tạo embedding (vector nhúng) cho vài triệu hoặc vài trăm triệu dòng dữ liệu thì Data Pipeline phải thực sự được tối ưu về thời gian, hiệu năng và chi phí.

Mặt khác, khi thực hiện Transformation (chữ T trong ETL), mô hình dữ liệu đầu ra phải hỗ trợ Agent trong việc truy vấn thông tin dễ dàng. Ví dụ, Agent rất dễ mắc sai lầm khi phải join nhiều nguồn thông tin với nhau và do đó Zero-Join pattern phải được áp dụng.

Hoặc, khi Agent không thể đọc dữ liệu với cấu trúc đan xen (nested) một cách hiệu quả, đòi hỏi việc sử dụng giải pháp làm phẳng dữ liệu (flat).

Như vậy, việc lịch sử lặp lại với mình sau 7 năm cũng chứng minh rằng Data luôn luôn là phần cốt lõi của hệ thống cho dù ứng dụng có là Dashboard, mô hình học máy truyền thống (classic ML) hay AI Agent (Generative AI).

Cũng như mình hay chia sẻ rằng doanh nghiệp không thể làm AI nếu như chưa có IA. IA ở đây chính là **Information Architecture**.

Trong thời gian tới, mình sẽ chia sẻ nhiều hơn về giải pháp của Google và các kiến thức liên quan đến Context và Data.
