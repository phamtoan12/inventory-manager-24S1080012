# inventory-manager-24S1080012
bài CNPM
products = []   # Danh sách chứa tất cả sản phẩm

def main():
    while True:
        print("\n" + "="*45)
        print("     QUẢN LÝ KHO HÀNG TẠP HÓA")
        print("="*45)
        print("1. Nhập hàng mới")
        print("2. Xem tồn kho")
        print("3. Cảnh báo hết hàng")
        print("4. Thoát")
        print("-"*45)
        
        choice = input("Chọn chức năng (1-4): ").strip()
        
        if choice == "1":
            print("→ Sẽ làm ở tính năng 1...")
        elif choice == "2":
            print("→ Sẽ làm ở tính năng 2...")
        elif choice == "3":
            print("→ Sẽ làm ở tính năng 3...")
        elif choice == "4":
            print("Tạm biệt!")
            break
        else:
            print("Lựa chọn không hợp lệ!")

if __name__ == "__main__":
    main()
    def view_inventory():
    print("\n" + "="*60)
    print("                DANH SÁCH TỒN KHO")
    print("="*60)
    if not products:
        print("Kho hiện tại trống!")
        return
    
    print(f"{'STT':<4} {'Tên sản phẩm':<20} {'Giá bán':>15} {'Số lượng':>12}")
    print("-"*60)
    for i, p in enumerate(products, 1):
        print(f"{i:<4} {p['name']:<20} {p['price']:>15,.0f}đ {p['qty']:>12}")
                if choice == "1":
            add_product()
        elif choice == "2":
            view_inventory()        # Đã thêm dòng này
        elif choice == "3":
            print("Sẽ làm ở bước sau...")
        elif choice == "4":
            print("Tạm biệt!")
            break
    def check_low_stock():
    print("\n" + "="*60)
    print("       CẢNH BÁO SẢN PHẨM SẮP HẾT (< 5 cái)")
    print("="*60)
    
    low_items = [p for p in products if p['qty'] < 5]
    
    if not low_items:
        print("Tất cả sản phẩm đều còn đủ hàng!")
        return
    
    for p in low_items:
        if p['qty'] == 0:
            print(f"→ {p['name']} - HẾT HÀNG HOÀN TOÀN!")
        else:
            print(f"→ {p['name']} - Chỉ còn {p['qty']} cái!")
                    elif choice == "3":
            check_low_stock()       # Đã thêm
