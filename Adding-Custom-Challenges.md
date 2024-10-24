Adding challenges to your own mod is easy, whether you want to create more challenges for the base game characters or create challenges for an entirely separate modded character.

First, you'll have to add Curated Challenges as a dependency to your IntelliJ project. You can do this in the pom.xml class under the "dependencies" section. It may look something like this:

```java
        <dependency>
            <groupId>CuratedChallenges</groupId>
            <artifactId>CuratedChallenges</artifactId>
            <version>1.0.0</version>
            <scope>system</scope>
            <systemPath>C:/Program Files (x86)/Steam/steamapps/workshop/content/646570/3337015720/CuratedChallenges.jar</systemPath>
        </dependency>
```

Next, we need to make a class for handling the challenge registration. This is necessary to make CuratedChallenges an optional dependency, so your mod doesn't fail to load if CuratedChallenges isn't also active. You can just copy and paste this:

```java
public class CuratedChallengesHandler {
    private static final String MOD_ID = "CuratedChallenges";
    private static boolean isLoaded = false;
    private static Method registerChallengeMethod = null;
    private static Class<?> challengeDefinitionClass = null;

    static {
        if (Loader.isModLoaded(MOD_ID)) {
            try {
                Class<?> apiClass = Class.forName("curatedchallenges.util.CuratedChallengesAPI");
                challengeDefinitionClass = Class.forName("curatedchallenges.interfaces.ChallengeDefinition");
                registerChallengeMethod = apiClass.getMethod("registerChallenge", challengeDefinitionClass);
                isLoaded = true;
            } catch (ClassNotFoundException | NoSuchMethodException e) {
                // Silent fail - mod is not loaded or incompatible
            }
        }
    }

    public static boolean isCuratedChallengesLoaded() {
        return isLoaded;
    }

    public static void registerChallenge(Object challenge) {
        if (isLoaded && registerChallengeMethod != null && challengeDefinitionClass != null) {
            try {
                if (challengeDefinitionClass.isInstance(challenge)) {
                    registerChallengeMethod.invoke(null, challenge);
                }
            } catch (Exception e) {
                // Silent fail - registration failed
            }
        }
    }
}
```

After you've done that, you can begin making a challenge. Let's say you want to make a challenge for the Downfall character, Hexaghost. You start with a bunch of Clashes and have a special rule that states "Whenever you play Clash, enter Divinity." Let's get the essentials down:

Create a class that implements ChallengeDefinition:

```java
public class Clashtastic implements ChallengeDefinition {
    public static final String ID = "CLASHTASTIC";

    @Override
    public String getId() {
        return ID;
    }

    @Override
    public String getName() {
        return "Clashtastic!";
    }

    @Override
    public AbstractPlayer.PlayerClass getCharacterClass() {
        return TheHexaghost.Enums.THE_SPIRIT;
    }

    @Override
    public ArrayList<AbstractCard> getStartingDeck() {
        ArrayList<AbstractCard> deck = new ArrayList<>();

        for (int i = 0; i < 10; i++) {
            deck.add(new Clash());
        }

        return deck;
    }

    @Override
    public ArrayList<AbstractRelic> getStartingRelics() {
        ArrayList<AbstractRelic> relics = new ArrayList<>();
        relics.add(RelicLibrary.getRelic(SpiritBrand.ID).makeCopy());
        return relics;
    }

    @Override
    public String getSpecialRules() {
        return "Whenever you play Clash, enter #yDivinity.";

    }

    @Override
    public String getWinConditions() {
        return "Complete Act 3.";
    }

    @Override
    public List<WinCondition> getWinConditionLogic() {
        List<WinCondition> conditions = new ArrayList<>();
        conditions.add(new CompleteActWinCondition(3));
        return conditions;
    }
}
```

You can implement more methods into this class if you wish, from ChallengeDefinition. For example, you can adjust the player's starting gold, add/remove relics or cards from pools, and more. Feel free to look at my project's code for examples on how to do that.

Okay, so we need to implement the whole "When you play Clash, enter Divinity" thing. Here's how you can do that, or anything that isn't directly supported with ChallengeDefinition.

Let's make a patch for Clash. Note that you should wrap the patch in the "if ID is current challenge" logic below so it's only active when your challenge is. Make sure to follow a format similar to this so that the patch is optional, meaning your mod won't crash if Curated Challenges isn't also active:

```java
@SpirePatch(
        optional = true,
        clz = Clash.class,
        method = "use"
)
public class ClashtasticPatch {
    private static final String CURATED_CHALLENGES_CLASS = "curatedchallenges.CuratedChallenges";
    private static boolean isCuratedChallengesLoaded = false;
    private static Object curatedChallengesInstance = null;

    static {
        try {
            Class.forName(CURATED_CHALLENGES_CLASS);
            isCuratedChallengesLoaded = true;
            Class<?> curatedChallengesClass = Class.forName(CURATED_CHALLENGES_CLASS);
            curatedChallengesInstance = curatedChallengesClass.getDeclaredField("currentChallengeId").get(null);
        } catch (Exception e) {
            isCuratedChallengesLoaded = false;
        }
    }

    @SpirePostfixPatch
    public static void Postfix(Clash __instance, AbstractPlayer p, AbstractMonster m) {
        if (isCuratedChallengesLoaded &&
                curatedChallengesInstance != null &&
                Clashtastic.ID.equals(curatedChallengesInstance)) {
            AbstractDungeon.actionManager.addToBottom(new ChangeStanceAction(DivinityStance.STANCE_ID));
        }
    }
}
```

Okay, we have the definition class and the logic done, and there's only one more thing to do! In your main mod class, under the receivePostInitialize method, insert this:

```java
    public void receivePostInitialize() {

        // other code

        if (CuratedChallengesHandler.isCuratedChallengesLoaded()) {
            CuratedChallengesHandler.registerChallenge(new Clashtastic());
        }
        
    }
```

And that's it! Feel free to make as many challenges as you wish. You should then see your challenge under the selected character and have the option to play it.

![image](https://github.com/user-attachments/assets/ecb304a9-f5ab-4059-bab3-65041c0bd9d8)

Clashtastic!

Feel free to message me on Discord if you need additional help (Cany0udance).