Phần tử được chọn khi lớp phủ chưa có thứ tự lớp là `header`. Vì các thẻ HTML như các tờ giấy xếp chồng lên nhau. Thẻ `header` được đặt ở tầng 10. Nếu lớp phủ .overlay chưa có z-index, nó sẽ nằm ở tầng thấp hơn, nên bị header đè lên. Kết quả là khi bấm vào vùng trên cùng, bạn sẽ bấm trúng header chứ không phải lớp phủ.

Điểm tựa của nút Đóng khi bỏ position của hộp là `.overlay`. Vì nút đóng dùng `position: absolute`, nghĩa là nó sẽ tìm thẻ cha gần nhất có đặt position để bám vào làm mốc. Bình thường nó bám vào `.dialog` . Khi xóa dòng đó đi, nút Đóng sẽ nhìn lên thẻ cha tiếp theo là `.overlay` và bám vào góc trên bên phải của màn hình.





