1.In the example User class, change from name to separate first and last name attributes, and then add a method called full_name that returns the first and last names separated by a space. Use it to replace the use of name in the formatted email method.
```
class User
   attr_accessor :first_name, :last_name, :email
 
   def initialize(attributes = {})
      @first_name = attributes[:first_name]
      @last_name = attributes[:last_name]
      @email = attributes[:email]
   end
 
   def formatted_email
     "#{@first_name} #{@last_name} <#{@email}>"
   end
 
   def full_name
     "#{@first_name} #{@last_name}" 
   end
end
```
2.Add a method called alphabetical_name that returns the last name and first name separated by comma-space.
```
 def alfabetical_name
     "#{@first_name}, #{@last_name}"
 end
```
3.Verify that full_name.split is the same as alphabetical_name.split(’, ’).reverse.
```
https://drive.google.com/open?id=17BY9ZSNw3G2P0sOe-LW5Mm_nPFfdSbGJ