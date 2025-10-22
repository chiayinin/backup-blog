---
title: '【2020 12th鐵人賽】Ruby名詞解釋總匯 - Day 7 : Ruby中的「Hash」'
date: 2022-10-30 21:45:49
updated: 2022-10-30 21:45:49
tags:
- 12th鐵人賽
- Ruby
categories: 鐵人賽
---
![https://ithelp.ithome.com.tw/upload/images/20200914/20129424BKqGzGi7pf.png](https://ithelp.ithome.com.tw/upload/images/20200914/20129424BKqGzGi7pf.png)
## 雜湊 Hash

**＊英文發音**
首先來聽聽英文發音～。
[![Yes](https://img.youtube.com/vi/bvEdZs6h-98/0.jpg)](https://www.youtube.com/watch?v=bvEdZs6h-98)

### 名詞解釋
Hash是由Key、Value所組成的資料，設計者只要根據Key值就可以取得相對應的資料唷！
雖然中文翻譯很奇怪，不過大家都是這麼稱呼的，實務上使用都是講hash。

### 如何建立hash？

1. 使用hash類別，new一個給他。
```ruby
 vegan = Hash.new
```
2. 使用大括號
```ruby
vegan = {}

# EX:
vegan = { name: 'Lisa', age:8 }
p vegan -> { :name => "Lisa", :age => 8 }
```

### ruby的hash有多種寫法？

* 舊式：箭頭式。
```ruby
# 字串寫法
vegan = { 'name' => "Lisa", 'age' => 8 }

# 符號寫法
vegan = { :name => "Lisa", :age => 8 }
```
但之前的章節說過使用「字串」的效能沒有「符號」好，所以這邊使用「**符號**」為主。

* 新式：Ruby 1.9版本之後的新式寫法，設計為現代、較類似JSON風格的寫法，給設計者方便的一種寫法。
```ruby
vegan = { name: 'Lisa', age:8 }
```

**＊該選擇哪一個版本的寫法呢？**
Ans：事實上使用舊式或新式寫法都可以，文件格式統一即可。

### 如何取出key或value的值？
因為hash是key跟value的組合，所以可以單獨使用方法來印出。
```ruby
p vegan.keys # 印出 [:name, :age]
p vegan.values # 印出 ["Lisa", 8]
```
印出來的是舊式的寫法，因為本質上是舊式的。

**＊索引號碼**
若是之前學過別的程式語言會不習慣ruby的方式，在ruby要用對的key才能拿到value。

例如想要拿到kk
```ruby=
p vegan["name"] # 別的程式語言，印出 nil
p vegan[:name] # Ruby 印出 "Lisa"
```

### 修改key的值怎麼做
```ruby
vegan = { name: 'Lisa', age:8 }
vegan[:name] = 'Jon'
p vegan # 印出來 { name:'Jon', age:8}
```

### 使用each，將資料一個個印出來。
```ruby=
vegan.each do |element|
  p vegan
end
```

多一個變數的寫法
```ruby
vegan.each do |key, value|
  puts key
  puts value
end
```

更多的使用方法依樣可以參考手冊唷！
[Hash 官方手冊](https://ruby-doc.org/core/Hash.html)


-----


## 回家作業
請依[官方手冊](https://ruby-doc.org/core/Hash.html)回答以下題目：
```ruby
hash_one = { a:37 , b:42 }
hash_two = { a:55 , c:77 }
hash_three = { a:66 , d:89}

1. 請印出以下結果。
a is 37
b is 42

2. 請印出以下結果。
{ a:55, b:42, c:77}

3. 請印出以下結果
{ a:37, b:42, c:77, d:89 }

```

### 參考答案
```ruby
1. hash.each do { |key, value| puts "#{key} is #{value}" }

2. hash_one.merge!(hash_two)

3. hash_one.merge!(hash_two,hash_three){ |key, v1, v2| v1 }
```


## 參考資料
* 為你自己學 Ruby on Rails[數字、字串、陣列、範圍、雜湊、符號](https://railsbook.tw/chapters/06-ruby-basic-2.html#range_class)

> 本文於 2020-09-14 發表在舊網站。
