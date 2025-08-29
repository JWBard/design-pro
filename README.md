public class numbers
{
    public static void Main(string[] args)

    {
        float[] fun = { 1.44f, 17.90f, 133.45f };
        float[] total = Totals(fun);
        Console.WriteLine(total[0] + " " +total[1]);
        float[] fun2 = { 8.96f };
        float[] total2 = Totals(fun2);
        Console.WriteLine(total2[0] + " " + total2[1]);
    }
    public static float[] Totals(float[] costs)
        {
        float sum = 0;
        for(int i = 0; i < costs.Length;i++)
        {
            sum += costs[i];
        }
        float sum2 = sum * 1.0825f;
        float[] taxed = { sum, sum2 };
       return taxed;
        }
}
