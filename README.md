using System;

namespace Task1
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.OutputEncoding = System.Text.Encoding.UTF8;

            Console.Write("Введіть ціле число (не менше 5 цифр): ");
            if (!long.TryParse(Console.ReadLine(), out long number))
            {
                Console.WriteLine("Помилка: введіть коректне ціле число.");
                return;
            }

            long reversed = 0;
            long temp = number;

            while (temp != 0)
            {
                long digit = temp % 10;
                reversed = reversed * 10 + digit;
                temp /= 10;
            }

            Console.WriteLine($"Результат: {reversed}");
        }
    }
}








using System;

namespace Task2
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.OutputEncoding = System.Text.Encoding.UTF8;

            Console.Write("Введіть текст: ");
            string text = Console.ReadLine() ?? "";

            Console.Write("Введіть кількість слів для видалення (X): ");
            if (!int.TryParse(Console.ReadLine(), out int x) || x < 0)
            {
                Console.WriteLine("Помилка: введіть невід'ємне ціле число.");
                return;
            }

            string[] words = text.Split(new char[] { ' ' }, StringSplitOptions.RemoveEmptyEntries);
            string result = "";

            for (int i = x; i < words.Length; i++)
            {
                if (result.Length > 0)
                {
                    result += " ";
                }
                result += words[i];
            }

            Console.WriteLine($"Результат: {result}");
        }
    }
}






using System;
using System.Globalization;

namespace Task3
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.OutputEncoding = System.Text.Encoding.UTF8;

            Console.WriteLine("Площу якої фігури ви хочете обчислити?");
            Console.WriteLine("1. Квадрат");
            Console.WriteLine("2. Круг");
            Console.WriteLine("3. Прямокутник");
            Console.WriteLine("4. Трикутник");
            Console.Write("Ваш вибір: ");

            string shape = Console.ReadLine();
            double area;

            switch (shape)
            {
                case "1":
                    {
                        double side = ReadDouble("Введіть довжину сторони квадрата: ");
                        area = side * side;
                        Console.WriteLine($"Площа квадрата: {area}");
                        break;
                    }
                case "2":
                    {
                        double radius = ReadDouble("Введіть радіус круга: ");
                        area = Math.PI * radius * radius;
                        Console.WriteLine($"Площа круга: {area}");
                        break;
                    }
                case "3":
                    {
                        double width = ReadDouble("Введіть першу сторону прямокутника: ");
                        double height = ReadDouble("Введіть другу сторону прямокутника: ");
                        area = width * height;
                        Console.WriteLine($"Площа прямокутника: {area}");
                        break;
                    }
                case "4":
                    {
                        double triangleBase = ReadDouble("Введіть довжину основи трикутника: ");
                        double triangleHeight = ReadDouble("Введіть висоту трикутника: ");
                        area = triangleBase * triangleHeight / 2.0;
                        Console.WriteLine($"Площа трикутника: {area}");
                        break;
                    }
                default:
                    Console.WriteLine("Невідома фігура.");
                    break;
            }
        }

        // Зчитування дробового числа (підтримує і крапку, і кому)
        static double ReadDouble(string prompt)
        {
            while (true)
            {
                Console.Write(prompt);
                string input = (Console.ReadLine() ?? "").Replace(',', '.');
                if (double.TryParse(input, NumberStyles.Float, CultureInfo.InvariantCulture, out double value))
                {
                    return value;
                }
                Console.WriteLine("Помилка: введіть коректне число (наприклад, 2.5 або 2,5).");
            }
        }
    }
}







using System;

namespace Task4
{
    internal class Program
    {
        static void Main(string[] args)
        {
            Console.OutputEncoding = System.Text.Encoding.UTF8;

            Console.Write("Введіть текст: ");
            string text = Console.ReadLine() ?? "";

            char[] chars = text.ToCharArray();

            for (int i = 0; i < chars.Length; i++)
            {
                int position = i + 1;

                if (position % 15 == 0)
                {
                    chars[i] = '?';
                }
                else if (position % 3 == 0)
                {
                    chars[i] = 'X';
                }
                else if (position % 5 == 0)
                {
                    chars[i] = '9';
                }
            }

            string result = new string(chars);
            Console.WriteLine($"Результат: {result}");
        }
    }
}

