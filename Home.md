# The Art of Readable Code

## Phần I: Surface-Level Improvements

### Chương 2: Những cái tên bao hàm thông tin 
   + Tránh sử dụng nhưng tên chung chung (hoặc ít nhất biết được khi nào có thể sử dụng)  
   + Sử dụng tên cụ thể thay vì tên trườu tượng 
   + Gắn thông tin mở rộng bằng tiền tố hoặc hậu tố
   + Thống nhất độ dài của tên biến
   + Sử dụng định dạng để thể hiện tên ( camel , snake, underscore...)  
  
  
• Use specific words—for example, instead of Get , words like Fetch or Download might be
better, depending on the context.  
• Avoid generic names like tmp and retval , unless there’s a specific reason to use them.• Use concrete names that describe things in more detail—the name ServerCanStart() is
vague compared to CanListenOnPort().  
• Attach important details to variable names—for example, append _ms to a variable
whose value is in milliseconds or prepend raw_ to an unprocessed variable that needs
escaping.  
• Use longer names for larger scopes—don’t use cryptic one- or two-letter names for
variables that span multiple screens; shorter names are better for variables that span only
a few lines.  
• Use capitalization, underscores, and so on in a meaningful way—for example, you
can append “_” to class members to distinguish them from local variables.  
### Chương 3: Đặt tên tránh để bị hiểu nhầm

+ Ưu tiên sử dụng min,max trong các giới hạn
+ Ưu tiên sử dụng first,last trong các khoảng(dãy..)
  