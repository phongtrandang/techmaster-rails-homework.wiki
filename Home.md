Bài 1: Ruby excercises

class NumberOperation
  # count digit of number N
  def count_digit(number)
    string_number = number.to_s
    string_number.length
  end

  # find number modulo 5 and modulo 3 from array [a,b]
  def multiple_array (a,b)
  fizz_buzz = []
  fizz = []
  buzz = []
    for e in (a..b)
      if (e%3 == 0)
        fizz.push(e)
        puts 'fizz'
      elsif (e%5 == 0)
        buzz.push(e)
        puts 'buzz'
      elsif (e%3 == 0 && e%5 == 0)
        fizz_buzz.push(e)
        puts 'fizz-buzz'
      else
        puts e
      end
    end
  end

  # fibonacci in ruby
  def fibonacci(n)
    return n if (0..1).include? n
      (fibonacci(n - 1) + fibonacci(n - 2))
  end

  def prime_number(n)

    is_prime = true
    tmp = []

    if n == 0
      return 0
    elsif n == 1
      return 1
    end

    for i in (2..Math.sqrt(n))
      if n % i == 0
        is_prime = false
      end
    end

    if is_prime == true
      puts "#{n} is prime"
    elsif is_prime == false
      puts "#{n} is not prime"
    end

  end
end

class ArrayOperation
  # find reverse string
  def reverse_string(string)
    return string.reverse()
  end

  def find_duplicate_element(string)
    a = string.split("")
    a.select {|e| a.count(e) > 1}.uniq
  end

  # find equal element of 2 array
  def find_equal_element(first,second)
    third = []
    first.each_with_index do |f,i|
      second.each_with_index do |s, j|
        if s == f
          third.push(s)
        end
      end
    end
    return third
  end

end

str = ArrayOperation.new
# puts str.reverse_string("unicorn")
# puts str.find_duplicate_element('abcdefghijabccccdg')
# puts str.find_equal_element(['a','b','c','d'],['a','b'])

co = NumberOperation.new()
# puts co.count_digit(500)
# puts co.multiple_array(3,5)
# puts co.fibonacci(7);
puts co.prime_number(16)