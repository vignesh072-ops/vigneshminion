import java.util.Comparator;

public class Banana {
    private final int ripeness; // 0 = green, 10 = brown
    private final double sizeCm;

    Best bananas first: tasty ones, then the biggest.
    public static final Comparator<Banana> BEST_FIRST =
        Comparator.comparing((Banana b) -> !b.isTasty())
                  .thenComparingDouble(b -> -b.sizeCm);

    public Banana(int ripeness, double sizeCm) {
        this.ripeness = ripeness;
        this.sizeCm = sizeCm;
    }

    public boolean isTasty() {
        return ripeness >= 5 && ripeness <= 8;
    }

    public int getRipeness() {
        return ripeness;
    }

    @Override
    public String toString() {
        return String.format("Ripeness %d, %.1f cm, tasty: %b", ripeness, sizeCm, isTasty());
    }
}
