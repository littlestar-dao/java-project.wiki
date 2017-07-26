ภาษาที่มีคนใช้เรียงจากน้อยไปมากใน Region=Caribbean

SELECT Name,LANGUAGE,Percentage FROM `country` JOIN countrylanguage WHERE countrylanguage.CountryCode = country.Code && country.Region ='Caribbean' ORDER BY Percentage
