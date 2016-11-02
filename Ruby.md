# Step 1: Where's Ruby?

Type `which ruby` into the console. Replace the first line of the app below with that path (don't delete the shebang, though (`#!`)

```ruby
#!/Users/me/.rvm/rubies/ruby-2.1.2/bin/ruby
# SIMPLE RUBY ECHO SERVER EXAMPLE
def say(msg)
  STDOUT.puts msg
  STDOUT.flush
end

def input
  STDIN.gets.chomp
end

say 'welcome'
command = ''
while command != 'exit'
  command = input
  say command
end
```

save it as `echo.rb` and make it executable:

```bash
$ chmod +x ./echo.rb
```


# Step 2: Run it!

./websocketd  --port=8080 ./echo.rb