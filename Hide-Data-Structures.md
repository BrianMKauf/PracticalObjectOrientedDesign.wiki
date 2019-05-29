[Link to Chapter 2 Code](https://github.com/BrianMKauf/PracticalObjectOrientedDesign/blob/master/chapter_2.rb)
~~~
class ObscuringReferences
   attr_reader :data
   def initialize (data)
      @data = data
   end

  def diameters
    #0 is rim, 1 is tire
    data.collect {|cell|
      cell[0] + (cell[1] * 2) }
  end

end
~~~


* The diameters method depends upon the arrays structure, if the structure changes then this code must change. You also will have references to the arrays structure all over the code. You do not want to duplicate that 0 is rim and 1 is tire throughout your code when accessing data(which stores the array)

* In Ruby, it is easy to separate structure from meaning. Just as you can use a method to wrap an instance variable, you can use a Ruby Struct class to wrap a structure

~~~
class RevealingReferences
   attr_reader :wheels
   def initialize(data)
      @wheels = wheelify(data)
   end

   def diameters
       wheels.collect {|wheel|
          whel.rim + (wheel.tire * 2)}
   end

   Wheel = Struct.new(:rim, :tire)
   def wheelify(data)
       data.collect {|cell|
          Wheel.new(cell[0],cell[1])}
   end
end
~~~

* Now the diameters method has no knowledge of the internal structure of the array. All diameters knows is that the message wheels returns an enum and that each enumerated thing responds to rim and tire
   * i.e. Where we previously referenced cell[1] we are now referencing tire