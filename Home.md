module HelperMethods
  str = " "
  def titleize
    return str.split.capitalize unless str == "in" || "the" ||"of" ||"or" ||"from"
  end
end
