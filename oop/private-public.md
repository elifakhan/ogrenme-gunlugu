# Private ve Public Erişim Belirleyicileri

## Nerede karşılaştım?
Nesne yönelimli programlama (C++) dersinde sınıf içindeki verileri dışarıdan doğrudan erişime karşı korurken karşılaştım.

## Ne öğrendim?
`public` üyelerin sınıf dışından doğrudan erişilebilir olduğunu, `private` üyelerin ise yalnızca sınıf içinden erişilebilir ve kapsülleme (encapsulation) için kullanıldığını öğrendim.

## Örnek
```cpp
class Hesap {
public:
    Hesap(double bakiye) : bakiye_(bakiye) {}

    double bakiyeGetir() const {
        return bakiye_;
    }

private:
    double bakiye_; // sinif disindan dogrudan erisilmez
};
```

## Kaynak
[cppreference - Member access specifiers](https://en.cppreference.com/w/cpp/language/access.html)
