# Notice
Keep in mind the plugin only sorts the data, and does not provide the data.

# Creating your Leaderboard class
This is a simple form of how a Leaderboard class should look like.
```java
public class BlocksBrokenLeaderboard extends Leaderboard<UUID, Integer> {

    // We will likely need a static instance of the class
    // for adding people to the leaderboard as they join
    @Getter
    private static BlocksBrokenLeaderboard instance;
    // This manager contains all the code for getting "Profiles", which essentially just contain
    // the data we are wanting to sort.
    private final ProfileManager profileManager;

    // DecimalFormat is to make things look pretty. So the value would be 1,000,000 instead of 1000000
    private final DecimalFormat df = new DecimalFormat("###,###,###,###.##");

    // We are passing in a JavaPlugin parameter because
    // we will be running a runnable to refresh/update the leaderboard
    // every 5 seconds.
    public BlocksBrokenLeaderboard(JavaPlugin plugin) {
        super("blocks-broken", LeaderboardComparingType.HIGHEST_TO_LOWEST);
        instance = this;
        profileManager = ProfileManager.getInstance();

        // Get all the data that is loaded on-startup
        ArrayList<Profile> profiles = profileManager.getProfiles();
        ArrayList<UUID> uuids = new ArrayList<>();
        // Turn them to UUIDs
        profiles.forEach(profile -> uuids.add(profile.getUuid()));

        // Update the leaderboard with the list
        // and ensure replace is true, this will force
        // all entries that are not in the leaderboard already to be added
        update(uuids, true);

        new LeaderboardUpdateTask().runTaskTimerAsynchronously(plugin, 0, 20 * 5);
    }

    // This will essentially get the value in its raw form
    @Override
    public Integer getValue(UUID uuid) {
        Optional<Profile> profile = profileManager.getProfile(uuid);
        // This is essentially, if the profile exists, return the blocks broken.
        // If the profile doesn't exist, return 0.
        return (profile.map(Profile::getBlocksBroken).orElse(0));
    }

    // This will be the key that shows up when you 
    // search for the name.
    // You can customize this to show colors, fonts,
    // or whatever your heart desires.
    @Override
    public String parseKey(UUID uuid) {
        return Bukkit.getOfflinePlayer(uuid).getName();
    }

    // This will be the value that shows up when you search
    // for the value.
    // You can customize this to show colors, font, decimal format,
    // or whatever your heart desires.
    @Override
    public String parseValue(Integer integer) {
        return df.format(integer);
    }

    // This will be the "custom error message"
    // instead of showing the default "Error!" message
    // you can customize it.
    // Returning null will simply return the default error message
    @Override
    public String errorMessage() {
        return null;
    }

    // This runnable will be responsible for updating our current values in the leaderboard
    private class LeaderboardUpdateTask extends BukkitRunnable {

        @Override
        public void run() {
            update();
        }
    }
}
```

# Join Listener
```java
    // It is recommended you add
    // the player to the leaderboard when they join.
    @EventHandler
    public void onJoin(PlayerJoinEvent event) {
        Player player = event.getPlayer();
        UUID uniqueId = player.getUniqueId();
        profileManager.createProfile(uniqueId);

        BlocksBrokenLeaderboard.getInstance().update(Collections.singletonList(uniqueId), true);
    }
```

# Registering your Leaderboard
Note that `getDescription().getName()` will return the plugin's name.
```java
        BlocksBrokenLeaderboard blocksBrokenLeaderboard = new BlocksBrokenLeaderboard(this);
        LeaderboardManager lbManager = LeaderboardManager.getInstance();
        lbManager.register(getDescription().getName(), blocksBrokenLeaderboard);
```