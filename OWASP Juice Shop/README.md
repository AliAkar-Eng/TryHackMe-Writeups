1)SQL injection:
intercepted login page and filled email with " ' or 1=1--" and successfuly logged in as admin

tried valid email but as "valid email" --" to bypass password

2)Brute Force

used burpsuite sniper attack and tried to brute force my way in the admin password using seclists best 1050.txt and it worked we got password admin123

3)bypassed restriction using null poison byte

4)some enumeration led to find /#/adminstration page

5)intercepted basket page and succefully changed id from 1 to 2 viewing users id 2 basket

6)XSS

performed different xss attacks like DOM persisted and reflected xss

DONE

