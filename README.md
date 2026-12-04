import re
text="Contact us at the abc@gmail.com or xyz@yahoo.com"
pattern=r'[\w.-]+@[\w.-]+\.\w+'
result=re.findall(pattern,text)
print(result)
