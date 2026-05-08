## Simulated Genetics
* When breeding dogs, each parent factors 50% into a breeding.
  * 30% of that 50% is the parent’s SHOWN COAT.
  * 20% is the parent's carried coat(s).
* When breeding dogs with LONG AND SHORT COATS (German shepherds and Border collies), long is a simulated recessive:
  * Long x Long should always produce long coated puppies (100%)
  * Long x Short is 25% long
  * Short x Short is 8% long
* All breedings have a 1% chance to create either albinistic or melanistic pup equally.
  * Parent inheritance is the same, so an albinisitc or melanistic parent is more likely to have matching pups according to regular breeding rules.
* Mixed breedings should work and should still use these rules.
* Purebred breedings have a 2% chance of randomly generating another breed within the parents’ work group. (Currently only akitas and pits share a work group)
* Mixed breedings have a 5% chance of a random dog from either parent’s group. Randomly generated dogs use “spawning” mechanics and generate with a random coat.
* Wolves and dogs can crossbreed:
  * Wolf x Wolf will be 95% WOLF, and 5% BIOME-BASED DOG BREED
  * Wolf x Dog will be 45% PARENT DOG, 5% RANDOM BREED IN DOG PARENT GROUP, 45% WOLF and 5% BIOME-BASED DOG BREED

## Heat and cycles
Female dogs go into heat automatically. Female dogs in heat become pregnant when the first intact male dog touches them.

## Pregnancy
Gestation should take 72000 ticks (configurable), and once there are less than 10% pregnancy ticks left until birth, the mother dog will lay down and refuse to move.

Females track the amount of litters they have (updated after birth) and after 5 litters there is a 25% chance (50% in pedigree mode) the female becomes infertile.

Litters can be 1-4 puppies. There is a 10% chance for a false pregnancy, where the female goes into a heat cooldown instead of pregnancy. Male and female puppies are equally as likely to be born.

## Neutering
**Neutering** is permanently sterilizing a dog to prevent unwanted puppies and hormonal behavior.

Dogs can be neutered with a [[Sterilization Potion]]. 

Once neutered, female dogs will no longer enter [[heat|dog breeding#heat and cycles]], and male dogs can no longer get females pregnant. Sterilization is not reversible, and should be considered carefully.

Neutering dogs that are not going to be used for breeding has several advantages. It prevents all unwanted litters, and allows male and female dogs to be housed together without risk. While it doesn't solve all aggression, it can significantly reduce expression of [[dog aggression|dog attributes#aggression]] and potential injuries or deaths: neutered male dogs will not fight over females in heat, and neither sex will display alert behavior towards dogs of the same sex.

All dogs that spawn naturally in [[shelter]] structures are already neutered. Stray dogs may also randomly spawn neutered. 

## Coat color and length genetics

## Lethal genes
**Lethal genes** are coat colors that, in real life, are known to be overbred, unnatural, or associated with severe health issues that would impact the working ability of a dog. While health issues associated with recessive genes may not be fatal in real life, recessive coat colors which are associated with deafness, blindness, bone and muscle or digestive issues are considered lethal, as well as dogs who would throw lethal homozygous pups.

Breeding together two dogs with a lethal marker means there is a 75% chance their puppies will be stillborn. These puppies are never born at all, and simply do not ever appear when the birth timer is up. Remaining puppies from a litter with two lethal colored parents will always be born [[neutered|dog breeding#neutering]].

All [[white|coat colors and patterns#white]] dogs are considered lethal variants, as well as [[merle|coat colors and patterns#merle]] and some diluted coats. Other off-standard coats may be considered lethal. [[Albino|coat colors and patterns#albino]] is also always considered lethal. 

Lethal coat colors are defined per-breed, but crossbreeding cannot prevent lethal gene stillbirths. The only way to prevent lethal gene stillbirths is to pick parents carefully, and pick non-lethal coat colors to cross white or merle dogs with.

Which variants are lethal, and which are normal, are listed on the [[breed|breeds]] page.

## Sprint Speed
Upon breeding, the two parent dog's sprint speed multipliers are each averaged independently, and then a random deviation is applied. This random deviation is calculated by generating a number between -0.5 and 0.5 (biased towards 0) and multiplying it by the sum of the difference between the two parents and 5% of the total range. This means that the sprint speed multiplier in a dog produced by breeding can be up to 2.5% lower than their lowest parent, or 2.5% higher than the highest parent. However, the expected value is still the average of the two parents. When the value exceeds its' upper or lower limit, it gets lowered or raised according to the difference between it and the limit. This means that if the average of two parents is above the 85th percentile, it becomes more likely for the offspring dog to have a lower value as opposed to a higher one, and the opposite is true for dogs below the 15th percentile. Therefore, the chance of getting a better dog is 50% for any dog between the 15th and 85th percentiles, but worse dogs approach a 48% chance of improving while better dogs approach a 72% chance of being worse than their parents.

When breeding two dogs, the baby's sprint speed multiplier is determined by the following formula:

1. Get the absolute difference of the value of both parents
2. Add 5% of the total value range to the result of step one
3. Compute a value between -0.5 and 0.5 (the distribution is not equally likely)
4. Multiply the result of step two with the random value from step three
5. Add the average of the two parents' values to the result

If the resulting value is greater than the allowed maximum, or smaller than the allowed minimum, the difference towards that allowed extreme is respectively subtracted/added from/to the value. 