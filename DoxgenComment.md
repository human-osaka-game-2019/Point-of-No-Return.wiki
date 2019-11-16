# DoxgenComment

変数
```
//! 1行コメント
```
関数
```
/**
 * @brief 説明（～する関数）
 * @param[in] a(引数名) 引数の説明
 * @param[out] b(引数名) 引数の説明
 * @return bool 戻り値の説明
 * @details 注意点
 */
bool function(int a, int &b) {
    b = a + 3;
    return true;
}
```
クラス
```
/**
 * @brief 説明
 * @details 注意点
 */
class Cclass
{
public:
    /**
     * @brief コンストラクタの簡単な説明
     */
    Cclass(){}
    /**
     * @brief デストラクタの簡単な説明
     */
    ~Cclass(){}
};
```
名前空間
```
/**
 * @brief 説明
 * @details 注意点
 */
namespace Namae
{

}
```
enum
```
/**
 * @enum Enum
 * 列挙体の説明
 */
enum Enum {
    //! 列挙体の各要素へのコメント
    EnumItem1 = 0x00,

    //! 列挙体の各要素へのコメント
    EnumItem2 = 0x01
};
```

[参考にしたサイト1](https://qiita.com/wakaba130/items/faa6671bd5c954cb2d02)  
[参考にしたサイト2](https://qiita.com/inabe49/items/23e615649e8539d857a8)
