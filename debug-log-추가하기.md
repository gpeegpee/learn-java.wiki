## class name이 proguard로 난독화 되는 경우
* Use simpleName or name

package com.github.javaexam
class MainActivity : AppCompatActivity()

2021-01-16 23:12:08.596 4696-4696/com.github.javaexam I/Test: canonicalName:com.github.javaexam.MainActivity
2021-01-16 23:12:08.596 4696-4696/com.github.javaexam I/Test: simpleName:MainActivity
2021-01-16 23:12:08.596 4696-4696/com.github.javaexam I/Test: declaredClasses:[Ljava.lang.Class;@db980e6
2021-01-16 23:12:08.596 4696-4696/com.github.javaexam I/Test: declaringClass:null
2021-01-16 23:12:08.596 4696-4696/com.github.javaexam I/Test: enclosingClass:null
2021-01-16 23:12:08.596 4696-4696/com.github.javaexam I/Test: name:com.github.javaexam.MainActivity
2021-01-16 23:12:08.596 4696-4696/com.github.javaexam I/Test: packageName:com.github.javaexam
2021-01-16 23:12:08.596 4696-4696/com.github.javaexam I/Test: localClassName:MainActivity

2021-01-16 23:16:25.345 5095-5095/com.github.javaexam I/Test: canonicalName:com.github.javaexam.MainActivity.inclass
2021-01-16 23:16:25.345 5095-5095/com.github.javaexam I/Test: simpleName:inclass
2021-01-16 23:16:25.345 5095-5095/com.github.javaexam I/Test: declaringClass:class com.github.javaexam.MainActivity
2021-01-16 23:16:25.345 5095-5095/com.github.javaexam I/Test: enclosingClass:class com.github.javaexam.MainActivity
2021-01-16 23:16:25.345 5095-5095/com.github.javaexam I/Test: name:com.github.javaexam.MainActivity$inclass