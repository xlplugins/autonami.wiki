## PHP functions to interact with Autonami CRM Contact

### Autonami Pro plugin is required

Code to place in the beginning.
`
/**
 * Autonami Pro plugin is required
 */
if ( ! class_exists( 'BWFCRM_Contact' ) ) {
	return;
}
`